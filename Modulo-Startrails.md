# Módulo 5: Trazas de Estrellas (Startrails)

Especializado en transformar cientos de fotos fijas en espectaculares círculos de movimiento celeste con acumulación secuencial en streaming SIMD y recuperación cartesiana de color en Rust (`accumulate_startrail_step_rs` y `recover_star_trail_colors_rs`).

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
* **Barra de Progreso Integrada en Lienzo (`CanvasFooterBar`, Novedad v0.17.0):**
  * Muestra el porcentaje y fotograma activo directamente en la base del lienzo con soporte de cancelación reactiva instantánea.

---
