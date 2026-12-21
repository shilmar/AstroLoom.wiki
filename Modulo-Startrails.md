# Módulo 5: Trazas de Estrellas (Startrails)

Especializado en transformar cientos de fotos fijas en espectaculares círculos de movimiento celeste con acumulación secuencial en streaming SIMD y recuperación cartesiana de color en Rust (`accumulate_startrail_step_rs` y `recover_star_trail_colors_rs`).

* **Flujo y Secciones de Trabajo:**
  1. `1. Calibración y Tomas`: carga las tomas *Lights*, *Darks*, *Flats*, *Bias* y *Suelo*.
  2. `Corrección Óptica de Lente (.lcp)`: activa opcionalmente la rectificación de distorsión geométrica y TCA (si hay *Master Flat*, el viñeteo del perfil se desactiva automáticamente).
  3. `2. Fusión de Suelo Limpio (Separación Cielo / Suelo)`: define o detecta por IA la máscara de horizonte justo tras elegir el perfil óptico, alineada automáticamente con la geometría del objetivo.
  4. `3. Algoritmo de Trazas (Cielo)`: elige *Máximo Estándar* o *Efecto Cometa*, supresión de satélites, relleno de huecos y realce de color estelar.
  5. `4. Vídeo Time-Lapse de la Circumpolar (Opcional)` y `5. Exportación y Acabado`.
* **Modos de Apilado:**
  * *Máximo (Lighten):* El modo clásico que mantiene los trazos continuos sin oscurecer.
  * *Efecto Cometa:* Añade una cola decreciente a cada estrella para emular una lluvia de meteoros.
  * *Relleno de Huecos (Gap Filling):* Si la cámara tardó 1 segundo entre foto y foto, este filtro rellena las micro-interrupciones para que las trazas sean líneas continuas perfectas.
* **Purga Inteligente Anti-Satélites por Transformada de Hough (Novedad v0.17.0):**
  * Detección geométrica lineal ultrarrápida a escala 50% basada en `cv2.HoughLinesP` con evaluación monocanal.
  * Identifica y suprime con precisión matemática las estelas rectilíneas de satélites artificiales y trayectorias de aviones sin degradar las trazas circumpolares naturales de las estrellas.
* **Eliminación de Tráfico Aéreo:**
  * Detecta y suprime automáticamente las luces intermitentes rojas y verdes de los aviones para que no estropeen las trazas.
* **Suelo Estático:**
  * Fusiona una toma limpia del terreno para que los árboles o rocas se vean nítidos y libres de ruido.
* **Pestañas de Calibración Unificadas y Master Flat (Novedad v0.18.0):**
  - Soporte integral de calibración científica mediante pestañas especializadas: **Lights** (tomas de trazas), **Darks** (ruido térmico), **Flats** (viñeteo y motas ópticas), **Bias** (ruido de lectura) y **Suelo** (paisaje estático).
  - Generación y aplicación matemática automática de Master Flat para corregir la caída perimétrica de luz y manchas antes de acumular las trazas estelares.
* **Gestor Tabular y Cronograma de Sesión (`SeriesFilesTableWidget` y `SessionTimelineWidget`, Novedad v0.18.0):**
  - Tabla de fotogramas enriquecida con miniaturas cacheadas en memoria, lectura de metadatos EXIF e indicadores de calibración.
  - Cronograma visual interactivo que permite seleccionar, aislar o recortar segmentos temporales de la noche con un solo gesto del ratón.
* **Barra de Progreso Integrada en Lienzo (`CanvasFooterBar`, Novedad v0.17.0):**
  * Muestra el porcentaje y fotograma activo directamente en la base del lienzo con soporte de cancelación reactiva instantánea.

---
