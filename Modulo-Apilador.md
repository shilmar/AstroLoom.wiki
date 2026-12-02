# Módulo 1: Apilador (Stacker)

El apilador combina múltiples tomas cortas para emular una única exposición ultra-limpia sin ruido y sin que las estrellas salgan movidas por la rotación de la Tierra.

### Pestañas de Archivos
* **Botones Superiores de Ingesta:** En la cabecera superior, justo encima del selector de pestañas, los botones **«Añadir Tomas...»** y **«Limpiar Pestaña»** permanecen siempre visibles y a mano sin importar la longitud de tu lista de archivos.
* **⭐ Lights (Tomas de luz):** Las fotos principales de tu cielo nocturno.
* **🌑 Darks (Tomas oscuras):** Fotos tomadas con la tapa del objetivo puesta a la misma temperatura e ISO. Sirven para eliminar píxeles calientes (*hot pixels*) y ruido térmico.
* **💡 Flats (Tomas planas):** Fotos a una superficie blanca uniforme con el mismo enfoque y apertura. Eliminan el viñeteo de las esquinas y las manchas de polvo del sensor.
* **⚡ Bias (Tomas de lectura):** Fotos ultrarrápidas con tapa puesta (mínima velocidad de obturación). Eliminan el ruido de lectura electrónico del sensor.
* **🏞️ Suelo (Foreground):** Una o varias tomas fijas enfocadas y expuestas especialmente para el paisaje terrestre.
* **Calibración Matemática en Espacio Puro CFA (Pre-Debayer In-Place en Rust):** Al cargar tomas maestras de calibración (Darks, Flats, Bias), AstroLoom sustrae el exceso térmico y corrige el viñeteo directamente sobre los fotodiodos de la matriz Bayer mediante el módulo nativo en Rust (`streaming_io.rs`) antes de la interpolación de color, operando *in-place* con 0 bytes de RAM adicional, garantizando máxima fidelidad cromática y cero artefactos de esquina.

### Opciones Clave del Apilador
* **Tipo de Salida:**
  * **📷 Imagen Fija (Compuesto único):** Apila todas las tomas del lote en un archivo final TIFF de 32 bits de rango dinámico superior, ideal para fotografía fija y posterior revelado.
  * **🎬 Vídeo Time-Lapse (Sub-stacking / Ventana Deslizante):** Genera un vídeo continuo `.mp4` en alta definición (1080p, 4K) donde cada fotograma es el resultado de apilar una ventana móvil de tomas consecutivas ($W$). Logra un time-lapse nocturno con la nitidez y limpieza de ruido de una toma de estudio, manteniendo la rotación fluida y natural del cielo estrellado.
* **Parámetros de Vídeo Time-Lapse (Sub-stacking):**
  * *Ventana Deslizante ($W$):* De 3 a 15 tomas (por defecto: 5 tomas). Muestra en directo la ganancia de señal/ruido ($+2.2\times$ SNR, $+1.2\text{ EV}$).
  * *Paso ($Stride$):* Paso 1 (vídeo completo y fluido a 24/30 FPS) o Paso $W$ (bloques discretos acelerados).
  * *Ponderación Temporal:* Gaussiana (máxima nitidez temporal y fidelidad a fenómenos efímeros), Uniforme (máxima reducción de ruido térmico) o Triangular.
  * *Suelo en Vídeo:* Suelo Limpio Apilado (para trípode fijo, erradica el ruido en sombras terrestres) o Suelo de Toma Central (para paneos y sliders motorizados).
  * *Exportación:* Generación directa en contenedor MP4 y casilla para exportar la secuencia completa de imágenes individuales JPEG.
* **Método de Alineación y Registro Estelar:**
  * Detección automática de patrones estelares (ORB/AKAZE) y refinamiento subpíxel por flujo óptico (*Lucas-Kanade*).
  * **Alineación Elástica No Rígida por Thin Plate Splines (TPS):** En tomas de cielo profundo o con montura de seguimiento (*tracker*), genera una malla elástica de deformación subpíxel con interpolación `cv2.INTER_LANCZOS4`, erradicando la distorsión periférica diferencial en las esquinas por rotación de campo en objetivos gran angular.
  * En modo vídeo, precomputa la cadena de homografías adyacentes en tiempo lineal $O(N)$ con consumo acotado de memoria RAM $O(W)$.
* **Auto-Selección Inteligente de Toma de Referencia:**
  * Al evaluar el cribado de tomas o iniciar el proceso, AstroLoom analiza las métricas de calidad óptica (menor FWHM, mayor censo estelar y contraste) y selecciona de forma automática la toma óptima como referencia maestra geométrica y fotométrica.
* **Diagnóstico Óptico 3x3 y Detección de Curvatura de Campo / Sensor Tilt:**
  * Al pulsar **«Analizar Calidad»**, la suite evalúa el FWHM y la excentricidad estelar en 9 zonas del sensor ($3\times 3$).
  * En la lista de tomas, el tooltip de calidad desglosa las medidas y clasifica anomalías individuales.
  * Además, al finalizar el análisis, el registro del sistema ofrece un informe global determinando si la sesión sufre de **Curvatura de Campo** (necesidad de corregir backfocus con el aplanador) o de **Inclinación de Sensor / Tilt Mecánico** (holguras en el enfocador o anillo adaptador).
* **Normalización Fotométrica Previa (Linear Fit):**
  * Ajuste lineal por canal ($I'_k = a_k \cdot I_k + b_k$) antes del rechazo Kappa-Sigma. Iguala la dispersión y el pedestal del fondo de cada toma respecto a la referencia, neutralizando gradientes dinámicos, nubes tenues pasajeras o cambios en la transparencia atmosférica.
* **Integración Kappa-Sigma Adaptativa Ponderada (Motor Rust en Caché L1):**
  * Ponderación matemática ejecutada en paralelo sobre la memoria caché L1/L2 de la CPU mediante kernels nativos en Rust (`kappa_sigma_kernel` con Quickselect $O(N)$), donde cada toma aporta al apilado en proporción inversa a su FWHM ($1 / \text{FWHM}^2$), maximizando la nitidez estelar y la relación señal/ruido (SNR) final sin degradar zonas afectadas por viento o peor seeing.
* **Modos de Integración de Suelo Terrestre:**
  * **Toma de Referencia:** Conserva el paisaje estático nítido de la toma maestra seleccionada.
  * **Min-Stack (Anti-ghosting / Vegetación):** Fusión por percentil mínimo ($P_{10}$) diseñada para eliminar ramas batientes, hierba mecida por el viento, vehículos o personas en movimiento en el horizonte.
  * **Mediana:** Fusión estadística para reducción uniforme de ruido térmico en paisajes terrestres completamente inmóviles.
* **Rechazo de Artefactos (Sigma-Clipping / MAD):**
  * Elimina automáticamente las rayas dejadas por satélites (Starlink), estrellas fugaces y aviones que crucen por el encuadre.
* **Detección de Horizonte por IA y Creación/Edición de Máscaras:**
  * **Auto-Detectar Suelo (IA 1-Click):** Segmenta automáticamente cielo y tierra con inferencia neuronal y refinamiento subpíxel por Filtro Guiado, incluyendo recuperación fotométrica adaptativa de ramas finas y follaje a resolución nativa.
  * **Pintar en Máscara:** Aplica al instante los trazos verde (cielo) o rojo (suelo) directamente sobre la máscara activa con centro sólido y borde suavizado local, ideal para retoques manuales inmediatos sin esperar ningún cálculo.
  * **Refinar con GrabCut:** Algoritmo de refinado matemático asistido por trazos. Permite aportar trazos de ambos colores o, si ya cuentas con una máscara base (ej. generada por IA), introducir únicamente trazos verdes o rojos para corregir zonas locales concretas.
  * **Expandir Suelo (+2px) / Contraer (-2px):** Dilatación y contracción morfológica perimétrica en un solo clic para asegurar que ramas finas queden cubiertas o para recortar transiciones no deseadas.
  * **Fusión Anti-Ghosting Continua (SDF):** Emplea campos de distancia con signo (*Signed Distance Function*) para generar una transición óptica suave de 2.5 px de radio (5 px en total) sin bandas translúcidas difusas. Protege de forma prioritaria las estructuras oscuras del suelo contra el cielo estrellado en movimiento, erradicando ramas fantasma y sangrado estelar en árboles y horizontes complejos.
* **Botón "Revelar en Editor ➔":** Una vez terminado el apilado estático, transfiere la imagen de 32 bits directamente a la mesa de revelado.

### Cómo añadir y usar perfiles de lente (`.lcp`)

AstroLoom busca automáticamente la corrección óptica de tu objetivo (distorsión geométrica, aberración cromática lateral TCA y viñeteo opcional) en el siguiente orden:
1. **Carpeta personal de AstroLoom:** `~/.astroloom/lens_profiles/` (y la carpeta `lens_profiles/` junto a la aplicación).
2. **Carpeta de Adobe Camera Raw / DNG Converter** (si está instalado en tu equipo).

#### ¿Qué hago si mi objetivo aparece sin perfil disponible?
Muchos objetivos gran angulares luminosos muy usados en fotografía nocturna (como **Irix**, **Samyang**, **Laowa** o **Viltrox**) ofrecen sus perfiles `.lcp` gratuitos en sus páginas oficiales:
- **Irix (11mm, 15mm, 21mm, 30mm, 45mm, 150mm):** Descarga el paquete `.lcp` desde `irixlens.com/support/`.
- **Samyang / Rokinon:** Disponibles en la sección *Download / Lens Profiles* de `samyanglens.com`.
- **Venus Optics (Laowa):** Disponibles en las fichas de producto o soporte de `venuslens.net`.
- **Biblioteca general (Nikon, Canon, Sony, Sigma, Tamron, Zeiss):** Si instalas gratuitamente **Adobe DNG Converter**, AstroLoom detectará automáticamente su carpeta de perfiles sin necesidad de copiar archivos.

**Instalación:** Pulsa el botón **`+ Importar .lcp`** en la sección *Corrección Óptica de Lente (.lcp)* (disponible en Apilador, Startrails, Panorámicas y Revelador), o copia el archivo `.lcp` dentro de `~/.astroloom/lens_profiles/` y pulsa **Refrescar**.

> **Nota sobre el viñeteo:** Si utilizas tomas de calibración **Master Flat**, AstroLoom dará prioridad absoluta a tu *Master Flat* y desactivará automáticamente el viñeteo del perfil de lente para evitar sobrecorregir las esquinas.

---
