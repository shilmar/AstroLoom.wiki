# Módulos 3 y 4: Eclipses (HDR y Collage)

* **Selector de Modo Solar / Lunar Ergonómico:** En la cabecera del módulo dispones de un selector por sub-pestañas integradas con iconografía visual específica (☀️ **Eclipse Solar** con corona dorada y 🌙 **Eclipse Lunar** con tinte cyan), lo que permite alternar instantáneamente entre los flujos de trabajo de corona solar y fases de sombra umbral.

### Módulo 3: Eclipses (HDR)
Durante un eclipse total de sol o de luna, el rango dinámico de la corona y el limbo solar/lunar excede con creces la capacidad lineal de cualquier sensor:

1. **Carga y Alineación Automática con Recorte ROI (Acelerado en Rust en v0.16.0):**
   * Carga la serie de exposiciones (desde tomas ultracortas de $1/4000\text{ s}$ para las protuberancias cromosféricas hasta $2\text{ s}$ o más para los tenues filamentos de la corona lejana).
   * El algoritmo calcula el centro y el radio del limbo mediante el kernel nativo multihilo en Rust `center_solar_disc_rs` con momentos espaciales en menos de 3 ms por toma (con escaneo radial refinado en dos pasadas, filtrado de tomas atípicas y suavizado *antialiasing* de 1 px en la máscara lunar) y delimita dinámicamente una **Región de Interés (ROI)** optimizada, acelerando el filtrado multiescala ~3x y reduciendo drásticamente el consumo de memoria RAM. Al abrir el **Visor Blink**, reutiliza la caché EXIF (ISO y exposición) ya escaneada para evitar lecturas repetidas.

2. **Fusión HDR Adaptativa y Estirado Asinh Luma (Acelerados en Rust en v0.16.0):**
   * Fusión de exposiciones en coma flotante de 32 bits acelerada con Rayon (`coronal_hdr_fusion_rs`) y estirado Asinh no lineal sobre el canal de luminancia (`asinh_stretch_luma_rs`) para proteger el color cromático de las llamaradas cromosféricas.
   * **Casilla "Traspaso gradual de exposición (anti-anillos de grano)":** En fusiones HDR convencionales, el corte brusco de tomas largas en el límite de saturación provoca un salto repentino en la varianza del grano local. Esta opción modula la ponderación suavemente mediante la relación de tiempos $t_i / t_{i-1}$, erradicando por completo los falsos anillos o halos anulares en las isófotas de bracketing al aplicar filtros de microcontraste posteriores.
   * **Casilla "Igualación fotométrica entre exposiciones (anti-costuras)":** Mide discrepancias reales de obturador y transparencia en celdas de 16 px suavizadas a 48 px respecto al apilado inicial, evitando microescalones entre exposiciones. Además, la alineación utiliza el radio lunar medido en la toma más corta no saturada y restringe la fusión al campo común observado sin replicar bordes.
   * **Casilla "Rechazar píxeles calientes y rayos cósmicos (anti-puntos)":** Descarta automáticamente en la fusión HDR picos aislados presentes en una única toma (píxeles calientes generados por temperatura elevada del sensor) evitando que la deriva de la montura los estampe en forma de pequeñas constelaciones de puntos de colores, manteniendo intactas las estrellas reales y protuberancias.

3. **Arsenal de Filtros Coronales Avanzados (Acelerados en Rust con Rayon):**
   * **Casilla "Límite interno automático (proteger limbo, protuberancias y perlas)":** Detecta desde los datos el borde blanco del limbo solar (*white rim*), protuberancias cromosféricas y perlas de Baily para excluirlos del soporte de los filtros coronales, limpiar la neblina H-alfa tenue antes de extraer detalle y conservar intacta la base HDR original en esas zonas sin generar halos ni artefactos.
   * **Steerable G2 (Freeman & Adelson 1991 / Weickert 1999) [Recomendado 2026]:** Calcula el tensor de estructura local de la corona para orientar analíticamente la respuesta de segunda derivada a lo largo de las líneas magnéticas locales. Sigue lazos cerrados y bucles curvados cerca del limbo con **más del 50% de reducción de ruido aleatorio** frente a filtros tangenciales.
     - *Deslizador Mezcla (Blend):* Regula la proporción de detalle direccional inyectado sobre la corona base.
   * **Gradiente Rotacional de Larson–Sekanina (Larson & Sekanina 1984):** Diferencia angular de segundo orden en coordenadas polares evaluada con interpolación cúbica de Keys ($a = -0.5$) libre de artefactos periódicos.
     - *Ángulo $\Delta\theta$:* Apertura angular de rotación (habitualmente $0.4^\circ$ para texturas ultra-finas o $1.0^\circ$ para chorros anchos).
     - *Casilla "Proteger protuberancias H-alfa (Anti-fantasmas)":* Analiza el exceso cromático $R/G > 1.12 \times \text{mediana}$ en la cromosfera y enmascara las protuberancias solares, impidiendo que generen copias fantasma oscuras a $\pm\Delta\theta$.
   * **Filtro SWAP / Misión PROBA2 de la ESA (Seaton et al. 2023):** Filtrado polar de mediana móvil ($\pm 15^\circ$) y compresión de potencia $I / (F + t_0)^{c_0}$ con reescalado por raíz cuarta en $[0.5, 2.0]$. **Genera una imagen solar autónoma completa**, revelando al mismo tiempo la estructura interna brillante y los filamentos externos tenues sin requerir mezclas adicionales.
     - *Ventana angular:* Sector azimutal de suavizado de fondo (por defecto $15.0^\circ$).
     - *Factor $c_0$:* Grado de compresión radial de la corona (por defecto $0.75$).
   * **WOW Bilateral Guiado Edge-Aware (Nativo en Rust en v0.17.1):** Descomposición à-trous con spline B3 normalizado, pares simétricos y pesos de rango calculados a partir de una guía sin bilateral, erradicando la inversión de signo en filamentos tenues y acelerado nativamente en Rust Rayon con filtrado gaussiano recursivo IIR.
     - *Escalas:* Número de niveles de descomposición de ondículas (por defecto 5).
     - *Casilla "Pesos de rango guiados":* Garantiza que el detalle fino mantenga siempre su signo fotométrico positivo y elimina halos en el limbo.
   * **NAFE (Noise Adaptive Fuzzy Equalization - Miloslav Druckmüller 2013 / Nativo en Rust en v0.17.1):** Ecualización difusa con vecindario de 129 px (12 componentes gaussianas), convoluciones FFT 2D nativas con `realfft` y compuerta de ruido adaptativa en el eje de intensidad ($12\times$ el ruido medido en la corona lejana), ejecutada en paralelo con Rust Rayon.
     - *Deslizador Sigma:* Umbral de adaptación de ruido difuso (por defecto $12.0$).
     - *Casilla "Modo de mezcla Overlay":* Combina el microcontraste NAFE en modo Superposición sobre la imagen base o muestra la salida directa.
   * **FNRGF Armónico Libre de Aliasing (Novedad v0.17.1):** Filtro de gradiente radial normalizado con descomposición armónica en frecuencia angular; procesa sectores equidistantes mediante FFT evitando completamente los patrones de muaré y aliasing de rejilla cartesiana en la corona media y exterior.
   * **Realce de Estructuras Oscuras / Cavidades y Canales de Filamentos (Novedad v0.17.1):** Deslizador dedicado para acentuar selectivamente las cavidades coronales oscuras y los canales de filamentos magnéticos donde la densidad del plasma es mínima, sin empastar el fondo ni saturar los bucles brillantes de plasma.
   * **Ecualización de Gradiente Crepuscular Asimétrico (Novedad v0.17.1):** Modela y neutraliza el gradiente asimétrico de cielo en el horizonte crepuscular durante la totalidad solar, permitiendo homogeneizar el fondo astronómico sin deformar la corona lejana.
   * **Ajustes de Precisión (Novedad v0.17.1):** Control independiente de **Radio Lunar Dual** (disco interno y limbo externo), **Balance Térmico Dual** para compensar gradientes térmicos del sensor, y botón de **Bypass A/B Instantáneo** para conmutar con un solo clic entre la vista procesada y la imagen original.
   * **NRGF Continuo (Normalizing Radial Gradient Filter):** Normalización radial $1/r^2$ con compuerta radial suave (*Radial Gate*).
     - *Casilla "Encadenar sectores angulares (chain)":* Restringe los perfiles a sectores angulares compartidos, evitando saltos de brillo en tomas con Luna descentrada o recortada por el encuadre.
   * **MGN Invariante (Morgan & Druckmüller 2014):** Descomposición multiescala en 6 frecuencias espaciales con adaptación dinámica a la escala de datos flotante (`data_scale`), eliminando variaciones de contraste por normalizaciones externas.
     - *Casilla "Ajuste polinómico local orden 2 en bordes (anti-halos MGN)":* Sustituye la media ponderada simple por un ajuste cuadrático local en la banda de borde de la máscara lunar para reducir halos conservando la invarianza de escala.
   * **Casilla "Normalización de detalle por anillos (Anti-quemado en Limbo)":** Mide la mediana y la dispersión MAD ($1.4826 \cdot \text{MAD}$) en anillos concéntricos de 2 px en torno al centro solar e interpola radialmente con función sigmoidal $\tanh$. Evita que el limbo solar brillante se sature en blanco puro o que el cielo exterior se empaste.

4. **Comparador Interactivo de Pantalla Dividida (Split-View, Novedad v0.17.1):**
   * Incorpora un modo de inspección en pantalla dividida interactiva con cortina deslizable en tiempo real:
     - **División Vertical:** Permite contrastar el antes (izquierda) y después (derecha) arrastrando la línea divisoria por el lienzo.
     - **División Horizontal:** Divide superior e inferior para evaluar la corona en diferentes elevaciones.
   * Totalmente fluido y reactivo, facilitando la calibración milimétrica de cualquier filtro coronal antes de consolidarlo.

5. **Pipeline Reactivo de Doble Fase (Proxy 50% y Render Final 1:1, Novedad v0.17.1):**
   * Mientras ajustas deslizadores y parámetros, el cálculo se evalúa instantáneamente sobre un proxy reactivo al 50% de resolución, reduciendo el tiempo de respuesta a décimas de segundo.
   * Al pulsar el botón de exportación o confirmar el procesado, AstroLoom ejecuta automáticamente el renderizado a máxima fidelidad 1:1 a resolución completa nativa.

6. **Exportación Nativa a PSD Multicapa (16 Bits):**
   * Pulsa el botón **"Exportar PSD Multicapa"** para generar automáticamente un proyecto `.psd` de 16 bits por canal listo para editores externos compatibles con PSD, estructurado en capas maestras estandarizadas (`Fondo HDR Base`, `01 NRGF`, `02 WOW Edge-Aware`, `09 NAFE`, `11 Steerable G2`, `15 Larson-Sekanina`, `16 SWAP`) con sus modos de mezcla nativos (`Normal`, `Overlay`), permitiendo ajustar la opacidad de cada filtro de forma no destructiva.

7. **Transferencia Directa de la Pila Coronal al Revelador:**
   * Pulsa el botón **«Transferir Pila Coronal al Revelador»** en la barra de acciones de la pestaña de Eclipses.
   * Se abrirá el diálogo interactivo de **Configuración de Pila Coronal Multicapa**, permitiéndote seleccionar qué filtros astronómicos computar (NRGF, SWAP, Larson-Sekanina, Steerable G2, NAFE, WOW Bilateral Guiado y MGN Multiescala).
   * Cada filtro viene preconfigurado con su modo de fusión óptimo (`Luminosidad`, `Trama`, `Luz Suave`, `Normal`) y su opacidad recomendada por defecto para un revelado físico equilibrado.
   * Un proceso en segundo plano asíncrono (`QThread`) calculará secuencialmente los filtros seleccionados sin bloquear la interfaz y conmutará automáticamente a la pestaña **2. Revelador / Editor**, montando toda la composición multicapa en el lienzo.
   * En el Revelador dispondrás de control total no destructivo: graduar opacidades, conmutar visibilidad con un clic, cambiar modos de fusión, retocar con el pincel de máscara o aplicar curvas tonales específicas a cada filtro.

8. **Calibración Espectral y Flujo de Trabajo:**
   * **Balance de Blancos Coronal Automático:** Muestrea fotométricamente el anillo coronal intermedio ($1.2 - 1.8 R_\odot$) para neutralizar dominantes de dispersión atmosférica manteniendo intacta la crominancia roja de las protuberancias solares ($H\alpha$).
   * **Reducción de Ruido Cromático Local:** Suavizado selectivo en los canales de color ($A, B$) guiado por la señal coronal con máscara protectora del limbo para suprimir grano térmico sin emborronar estructuras.
   * **Exportación y Envío:** Guarda directamente en formato **TIFF de 16 bits** de máxima calidad o pulsa **Enviar al Revelador** para transferir una imagen aplanada rápida o la pila completa multicapa.

### Módulo 4: Eclipses (Collage)
* Selecciona las fotos clave de las distintas fases (inicio parcial, totalidad, final parcial).
* Elige una trayectoria de composición: *Línea recta diagonal, Arco parabólico o Diamante concéntrico*.
* AstroLoom monta las fases en orden cronológico sobre tu foto de paisaje con espaciado regular y fusión transparente.

---
