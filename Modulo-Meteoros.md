# Módulo 6: Lluvias de Meteoros

El módulo de **Lluvias de Meteoros** está diseñado específicamente para capturar cientos de tomas a lo largo de una noche durante el pico de una lluvia de estrellas (Perseidas, Gemínidas, Líridas, etc.) y componer una imagen final donde todos los bólidos y meteoros reales converjan con rigor astronómico en el radiante celeste, eliminando automáticamente satélites y aviones, y fusionando cada traza sin emborronar las estrellas ni añadir ruido de fondo.

### 7.1 Filosofía y Arquitectura Híbrida

* **Escaneo Ultrarrápido en Binning 2:1 (Rust Rayon / C-Level):**
  * Analizar 100 a 200 fotos RAW de 24 a 45 megapíxeles a resolución nativa requeriría decenas de minutos. AstroLoom implementa un escaneo previo en submuestreo 2:1 optimizado con kernels paralelos en Rust (`meteor_positive_diff_and_stats_rs`), detectando todas las trazas de la sesión en pocos segundos (~8 a 18 s para 160 tomas RAW).
* **Fusión Fotométrica Garantizada en Resolución Nativa 1:1:**
  * Una vez curadas y seleccionadas las trazas en la tabla, el motor lee exclusivamente los archivos originales al 100% de su resolución nativa (por ejemplo, $6064 \times 4040$). El escalado de coordenadas y el recorte vectorial se realizan con precisión subpíxel, garantizando la máxima nitidez de los detalles del bólido sin artefactos ni pérdida de resolución.
* **Alineación Astrométrica y Reproyección al Radiante:**
  * Al girar la Tierra durante la noche, las constelaciones se desplazan por el encuadre. Si se apilaran las fotos directamente, las trazas no convergerían en su origen físico real. AstroLoom calcula matrices homográficas mediante asterismos y triángulos estelares respecto a una toma de referencia, rotando cada meteoro para que apunte fielmente al radiante de la lluvia activa.
* **Fusión por Cápsula Vectorial y Modo Aclarar (Lighten) Fotométrico:**
  * En lugar de insertar rectángulos toscos que ensucian el cielo, AstroLoom genera una cápsula vectorial continua subpíxel (`compute_meteor_capsule_mask_rs`) ceñida al trazo del meteoro con un desvanecimiento Hermite (*smoothstep*).
  * El motor calibra y neutraliza el fondo de cielo RGB local en cada fotograma antes de componer en modo *Aclarar (Lighten)* fotométrico directamente sobre el *bounding box* en Rust (`blend_meteor_capsule_lighten_rs`), sin crear matrices intermedias de 288 MB. Esto evita por completo halos blanquecinos o descompensación tonal, integrando el meteoro de forma natural sobre el fondo estelar limpio.

---

### 7.2 Flujo de Trabajo Paso a Paso

```mermaid
flowchart TD
    A["1. Ingesta de Serie Temporal"] --> B["2. Corrección Óptica de Lente (.lcp)"]
    B --> C["3. Máscara de Horizonte y Suelo"]
    C --> D["4. Detector de Meteoros y Trazas"]
    D --> E["5. Radiante Celeste y Clasificación"]
    E --> F["6. Fusión Fotométrica y Acabado"]
    F --> G["7. Exportación y Acabado"]
```

#### Paso 1: Ingesta de Serie Temporal
1. Haz clic en **"Cargar Serie..."** (o arrastra archivos) para añadir la serie continua de tomas (RAW, DNG, TIFF o FITS). Al cargar las tomas se detecta automáticamente el perfil de lente por EXIF.
2. Selecciona una toma base y pulsa **"Marcar REF"** para fijar el encuadre de referencia astronómica y composición.

#### Paso 2: Corrección Óptica de Lente (.lcp)
* Opcionalmente activa **"Corregir distorsión geométrica"** y elige un perfil `.lcp` o Lensfun (con corrección de aberración cromática lateral TCA y *Auto-Crop*).
* Cuando está activo, AstroLoom rectifica la previsualización, la detección de horizonte por IA, el escaneo rápido, las homografías hacia la toma de referencia, la fusión 1:1 y la exportación PSD multicapa. Esto mejora la alineación en bordes y el cálculo del radiante en objetivos gran angulares (14–24 mm) y mantiene coherencia geométrica si cargas un cielo apilado rectificado desde el Apilador.
* *Nota:* Si usas **"Cargar Cielo Apilado..."** en la Sección 6 con una imagen ya rectificada en el Apilador, AstroLoom la conserva sin aplicar una segunda corrección encima.

#### Paso 3: Máscara de Horizonte y Suelo
Para evitar que el viento en copas de árboles, antenas o luces en tierra provoquen falsas detecciones:
1. Haz clic en **"Detectar por IA"**, **"Cargar Archivo..."** o **"Del Apilador"**.
2. Si generas la máscara por IA con el perfil de lente activo, la segmentación se calcula directamente sobre la geometría rectificada; si cargas o importas una máscara sin rectificar, se adapta automáticamente al perfil activo durante el escaneo y la fusión.

#### Paso 4: Detector de Meteoros y Trazas
En el panel lateral izquierdo encontrarás los controles que gobiernan el algoritmo de detección diferencial:
* **Montura:** *Trípode Fijo (Suelo Estático)* o *Star Tracker (Seguimiento)* (con máscara fija o dinámica IA).
* **Sensibilidad Detección ($\sigma$):** Define cuántas desviaciones estándar por encima del ruido de fondo debe elevarse una traza para ser detectada (por defecto `4.2 σ`).
* **Longitud Mínima (px):** Filtra destellos de ruido térmico, rayos cósmicos o residuos estelares cortos en esquinas de gran angular (por defecto `24 px`; en objetivos muy luminosos/angulares con coma en bordes puede convenir subirlo a `35–45 px`).
* **Relación de Aspecto (Elongación):** Exige que el objeto sea visiblemente lineal (largo vs ancho), descartando estrellas puntuales o manchas circulares.
* **Filtros Inteligentes Anti-Parásitos:**
  * *Descartar trazas de satélites (Starlink):* Analiza la continuidad colineal a través de fotogramas contiguos (satélites que cruzan en 2 o 3 tomas sucesivas) y los cruces en 'X' dentro del mismo fotograma, clasificándolos automáticamente como satélite.
  * *Descartar balizas de aviones (Rojo/Verde):* Analiza la fotometría espectral a lo largo de la traza para detectar luces estroboscópicas rojas y verdes de navegación aérea.
  * *Clasificación de Esporádicos (Sección 5):* Compara la inclinación del vector de la traza respecto a la posición calculada del radiante astronómico. Las trazas que divergen por encima de la tolerancia se catalogan como "Meteoro Esporádico".

#### Paso 5: Escaneo, Galería de Culling y Radiante
1. Pulsa **"ESCANEAR SERIE DE METEOROS"**.
2. El motor procesará en segundo plano todas las tomas a gran velocidad. Al finalizar, la tabla inferior (**Galería de Trazas Detectadas / Culling Interactivo**) se poblará automáticamente con cada candidato hallado.
La tabla de culling es la herramienta central de supervisión del fotógrafo:
* **Información por Traza:** Cada fila muestra la casilla de inclusión, el ID único, el nombre de archivo origen, su clasificación (*Meteoro Radiante*, *Esporádico*, *Satélite*, *Avión*), longitud en píxeles, ángulo de inclinación, brillo de pico y divergencia en grados respecto al radiante.
* **Acciones Masivas Rápidas:**
  * **"Incluir Todos":** Activa todas las trazas del lote.
  * **"Descartar Aviones/Satélites":** Desmarca con un solo clic cualquier traza clasificada como avión o satélite.
  * **"Descartar Esporádicos":** Desmarca los bólidos erráticos que no proceden del radiante principal si deseas una composición purista de la lluvia.
* **Inspección en el Visor:**
  * Al hacer clic en cualquier fila de la tabla, el visor muestra la toma original correspondiente.
  * **Resaltar Traza:** Dibuja una retícula amarilla en forma de cápsula alrededor del meteoro activo con su etiqueta de ID y longitud.
  * **👁️ Resaltar Todas (Novedad v0.17.0):** Muestra de forma simultánea sobre el lienzo todas las cápsulas y etiquetas de los meteoros activos seleccionados, tanto sobre los fotogramas fuente individuales como re-proyectadas sobre la imagen compuesta de referencia.
  * **🔍 Centrar Traza (1:1):** Ajusta instantáneamente el zoom del visor al 100% centrado sobre el meteoro seleccionado para evaluar su color, detalle y veracidad sin tener que buscarlo manualmente.
  * **👁️ Ver Compuesto:** Botón conmutable que permite alternar entre la toma individual seleccionada y el compuesto final fusionado, manteniendo las retículas y selecciones sincronizadas en todo momento.
  * **Barra de Progreso Integrada (`CanvasFooterBar`, Novedad v0.17.0):** Monitorea el escaneo de la sesión y la fusión en la base del lienzo con cancelación reactiva.

#### Paso 6: Fusión Fotométrica y Generación del Compuesto
1. **(Solo en Trípode Fijo) Deslizador `Instante Cielo:`:** Permite elegir cualquier hora continua de la noche entre la primera y la última toma para encuadrar la Vía Láctea y el radiante sobre el paisaje sin perder los meteoros capturados horas antes o después (doble clic en `"Instante Cielo:"` restablece la toma de referencia).
   * Al moverlo, AstroLoom precompone en segundo plano los meteoros activos en una capa proxy ampliada (que conserva trazas inicialmente fuera de encuadre) y rota cielo, trazas, retículas y radiante en tiempo real (*O*(1)) manteniendo el suelo estático bajo la máscara de horizonte.
   * La fusión pesada desde RAWs originales no se dispara hasta pulsar el botón principal.
2. Cuando estés satisfecho con las trazas marcadas y el instante elegido, pulsa **"FUSIONAR LLUVIA DE METEOROS"**.
3. **Alineación Astrométrica en 3 Niveles (v0.20.0):** AstroLoom calcula automáticamente la transformación de cada fotograma hacia la toma de referencia mediante *Plate Solving* offline con interpolación temporal EXIF en rotación SO(3), respaldo por asterismos/ORB enmascarando el suelo y encadenamiento adyacente para sesiones largas, recalculando el radiante si cambias la toma de referencia.
4. En resolución nativa 1:1, si seleccionaste un instante distinto a la referencia (sin cielo apilado externo), el motor toma automáticamente como cielo base el fotograma real más cercano a esa hora para evitar huecos en esquinas u horizonte, reproyectando cada meteoro con precisión subpíxel sobre un paisaje limpio y estrellas puntuales.

#### Paso 7: Exportación y Sesión
* **💾 Guardar Compuesto:** Exporta la imagen final fusionada en formato TIFF de 16 o 32 bits de alta profundidad.
* **🚀 Enviar al Revelador:** Transfiere el resultado directamente a la pestaña *Editor / Revelador* para aplicar estirado GHS, curvas tonales o realce de color sin salir de AstroLoom.
* **📑 Exportar PSD Multicapa:** Genera un archivo `.psd` multicapa a 16 bits donde:
  * La capa base contiene la toma de referencia, el cielo rotado al instante elegido o el cielo apilado maestro.
  * Cada meteoro se exporta en una **capa independiente** configurada en modo de fusión *Aclarar*, recortada estrictamente a su recuadro de delimitación (*bounding box*) para optimizar el peso del archivo a unos pocos cientos de megabytes. Esto te permite ajustar la opacidad, borrar imperfecciones o aplicar máscaras individuales en editores compatibles con PSD.
* **💾 Guardar / Cargar Sesión (`.meteorloom`):** Guarda en un único archivo contenedor ZIP autocontenido la serie de tomas, exclusiones, referencia, parámetros, candidatos detectados, homografías, astrometría `SO(3)`, instante elegido (`target_time_ts`), radiante y todas las máscaras PNG de 8 bits (referencia y por frame) para reanudar o re-exportar en cualquier momento (reconstruyendo automáticamente la astrometría desde homografías y EXIF en sesiones antiguas cuando están disponibles).

---
