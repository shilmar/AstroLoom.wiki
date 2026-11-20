# Arquitectura y Motor Nativo en Rust (`astroloom_rs`)

### ⚡ Motor de Cómputo Nativo en Rust (`astroloom_rs` en v0.17.0)
A partir de las versiones **v0.14.0** a **v0.17.0**, AstroLoom incorpora un motor de cálculo numérico y renderizado de ultra-alta velocidad programado en Rust (`astroloom_rs` vía `PyO3`, `rust-numpy`, `rayon`, `nalgebra` y compresión paralela), totalmente integrado entre bastidores con la interfaz gráfica:
* **Fluidez Total a 60-160+ FPS:** El renderizado del lienzo (`MaskCanvas`) vuelca directamente a búferes de memoria continua `BGRA8888` compatibles de forma nativa con `QImage(Format_RGB32)`. Las alertas de clipping (`J`) y el comparador Antes/Después con cortina (`Y`) se procesan en microsegundos sin crear copias intermedias en NumPy ni capas secundarias de `QPixmap`.
* **Pipeline de Exportación Zero-Copy e In-Place en Rust (v0.17.0):** El grafo de capas se evalúa y fusiona en registros de CPU en un único bucle paralelo multihilo de Rayon en Rust, eliminando arrays temporales de NumPy y volcando a enteros `uint16` in-place, lo que acelera entre un 40% y 60% la exportación de proyectos `.devloom` y archivos PSD multicapa.
* **Purga Inteligente Anti-Satélites por Transformada de Hough (v0.17.0):** Escaneo geométrico de trazas lineales a escala 50% con evaluación monocanal de alta velocidad en circumpolares (`Startrails`), suprimiendo satélites artificiales y aviones mientras se preservan con fidelidad las estrellas y trazas circulares.
* **Barra de Progreso Unificada en Lienzo (`CanvasFooterBar`, v0.17.0):** Integración homogénea de barras de progreso contextuales directamente sobre la base del lienzo en todos los visores y módulos (Revelador, Circumpolares, Meteoros, Panorámicas, Eclipses y Apilador), con cancelación reactiva instantánea.
* **Purga Integral de Numba y Mapeo LUT 16 a 8 Bits en Rust (v0.16.0):** Eliminación total de dependencias LLVM/Numba, reduciendo 2.36 s en el arranque en frío. El estirado interactivo MTF, GHS y curvas tonales se evalúa en Rust Rayon (`apply_display_lut16_rs`, `apply_display_lut16_dual_rs`) a más de 4.000 FPS (0.24 ms por frame de 2 MP), con cálculo de histograma multihilo en OpenCV C++ AVX2/SSE.
* **Aceleración Nativa para Eclipses Solares (v0.16.0):** Centrado solar automático de sub-milisegundo por momentos (`center_solar_disc_rs`), estirado Asinh Luma preservando el color (`asinh_stretch_luma_rs`) y fusión coronal HDR adaptativa multiescala (`coronal_hdr_fusion_rs`) ejecutados en registros paralelos de CPU.
* **Caché LRU de Búferes con Presupuesto de RAM (v0.16.0):** Gestor inteligente de memoria para hitos del pipeline con cuota máxima configurable en MB/GB, purgando búferes antiguos y manteniendo el consumo de memoria acotado incluso en proyectos de alta densidad.
* **Resiliencia de Hardware y Fallback GPU a CPU en IA (v0.16.0):** StarNet++ v2 y AI Denoise detectan automáticamente desbordamientos de memoria de GPU (VRAM OOM) y conmutan en caliente a inferencia CPU sin bloquear el proceso ni perder el trabajo, alertando al usuario mediante una píldora visual en la barra superior.
* **Pincel Acelerado en Rust y Refresco por Dirty-Rects (v0.15.1):** Estampado continuo de trazos de pincel (`stamp_brush_stroke_rs`) con interpolación polinómica Hermite, cálculo analítico de región de interés (ROI) y actualización directa *in-place* sobre búferes compartidos sin reasignación de memoria de pantalla, permitiendo pintar máscaras a 60–144 FPS estables sin tirones ni latencia.
* **Curvas Selectivas Hue/Luma Fusionadas en Registros (v0.15.1):** Bucle paralelo compilado en Rust (`apply_hue_luma_curves_fused_rs`) que procesa simultáneamente las curvas de Tono vs Saturación y Luminancia vs Saturación, eliminando las conversiones intermedias de espacio de color RGB $\leftrightarrow$ HSV y multiplicando por más de 10 la tasa de refresco.
* **Pirámides de Mipmaps para Pincel y Gestión Ligera de Historial (v0.15.1):** Caché de máscaras de pincel multinivel (`brush_mask_preview` ≤1600 px y `brush_mask_draft` ≤800 px) e instantáneas ultraligeras de capas (`shallow_snapshot`) que excluyen arrays pesados de la pila de deshacer/rehacer, reduciendo drásticamente el consumo de memoria RAM.
* **Máscaras Vectoriales y Gradientes Analíticos en Rust (v0.15.0):** Kernels Rayon paralelos (`compute_linear_gradient_rs`, `compute_radial_gradient_rs`) para evaluar degradados analíticos continuos (Hermite smoothstep, lineal, exponencial, reflejado) a más de 120 FPS sin consumo dinámico en el heap.
* **Kernels Fused de Ajustes de Capa y Modos de Fusión (v0.15.0):** Evaluación conjunta en un solo ciclo multihilo (`apply_layer_adjustments_fused` y `apply_blend_mode_rs`) para exposición, contraste, altas luces, sombras, saturación, temperatura, tinte y curvas LUT con modos Normal, Screen, Luminosidad, Soft Light, Overlay y Multiply.
* **Máscaras de Rango de Color y Luminancia Compiladas (v0.15.0):** Segmentación instantánea por tono angular y luminancia (`generate_luminance_range_mask_rs`, `generate_color_range_mask_rs`) acelerada en Rust.
* **Filtrado Coronal Multihilo Científico (Eclipses):** Kernels dedicados en Rust con Rayon para segundas derivadas orientables por tensor de estructura (`steerable_g2_rs`), convolución rotacional de Keys ($a = -0.5$, `compute_larson_sekanina_rs`), mediana circular polar (`polar_circular_median_filter_rs`), pasos à-trous B3 guiados (`paired_b3_step_rs`), máscaras de protuberancias (`compute_red_excess_mask_rs`) y mapeo anular concéntrico (`display_detail_rings_rs`).
* **Ahorro Masivo de Memoria RAM:** La calibración de tomas RAW (Darks, Bias, Flats) opera *in-place* sobre la matriz nativa de fotodiodos sin copias en coma flotante (0 bytes de RAM adicional), y la extracción de gradientes RBF ahorra más de 1.3 GB de memoria en imágenes de 24 a 60 MP.
* **Poda Integral de Dependencias Externas:** Eliminadas las dependencias pesadas de `pytoshop`, `astropy` y `psutil`. AstroLoom ahora incluye lectores/escritores nativos en Rust para FITS (`fits_io`), PSD multicapa de 16 bits (`psd_writer`) y monitoreo de memoria del sistema operativo (`system_info`).
* **Ingesta Concurrente de Lotes:** Escaneo multihilo en paralelo de metadatos EXIF, dimensiones y niveles negros de cientos de archivos RAW en décimas de segundo al arrastrar carpetas al Apilador o Startrails.
* **Tiling ONNX y Filtro Guiado O(1):** Pre y post-procesado acelerado para StarNet++ v2 y NAFNet con ventanas 2D de Hann continuas, y refinado de bordes de horizonte con imágenes integrales (SAT) en ~21 ms.
* **Resiliencia Automática (*Drop-in Fallback*):** Si en algún entorno el módulo binario no estuviera presente, AstroLoom conmuta de forma transparente y automática a su motor de reserva en Python/NumPy sin que el usuario experimente errores.

### 🖥️ Cabecera de Telemetría Superior y Espacio Útil (v0.16.0 / v0.17.0)
Para maximizar el área de trabajo vertical dedicada al lienzo de revelado y apilado, se ha suprimido la barra de estado inferior (*status bar*), reubicando toda la información de diagnóstico y monitorización en la esquina superior derecha de la barra de pestañas:
* **Insignia del Motor:** Identifica en todo momento la versión activa de la suite (`● AstroLoom Engine v0.17.0`).
* **Píldora de Alerta Fallback GPU $\rightarrow$ CPU:** Si tu tarjeta gráfica se satura de memoria (VRAM) durante la ejecución de StarNet++ o AI Denoise, se enciende una píldora ámbar (`⚠️ Fallback CPU (VRAM)`) indicando que el proceso continuó en CPU de forma segura. Puedes pinchar en ella para ocultarla.
* **Monitor de RAM en Tiempo Real:** Muestra el porcentaje y los gigabytes de memoria en uso del sistema operativo (`RAM: XX% (used / total GB)`), actualizado mediante telemetría cada 2.5 segundos.
* **Botón de Registro de Actividad:** Abre una ventana flotante con el histórico cronológico de operaciones, advertencias, tiempos de ejecución y telemetría de depuración.

---

AstroLoom opera internamente en **precisión de coma flotante de 32 bits** sin pérdidas de rango dinámico. En la barra superior encontrarás las pestañas de sus diferentes módulos:

| Módulo | Función Principal |
| :--- | :--- |
| **1. Apilador (Stacker)** | Alinea decenas de tomas del cielo para reducir ruido digital y fusiona el paisaje terrestre con máscara de horizonte. |
| **2. Revelador / Editor** | Motor no destructivo de procesado astronómico: estirado hiperbólico (GHS), desacoplo de estrellas con IA, resplandor cósmico Orton y capas. |
| **3. Eclipses (HDR)** | Fusión de tomas con diferentes tiempos de exposición para revelar desde la luna hasta los filamentos tenues de la corona solar. |
| **4. Eclipses (Collage)** | Monta la evolución cronológica del eclipse a lo largo de una trayectoria estética sobre el paisaje. |
| **5. Startrails** | Genera trazas circulares continuas o con efecto cometa eliminando aviones y satélites. |
| **6. Lluvias de Meteoros** | Detecta bólidos en cientos de tomas, los reproyecta al radiante celeste compensando la rotación terrestre y los compone con flujo neto. |
| **7. Panorámicas** | Une mosaicos multi-panel horizontal y vertical con compensación de estrellas y terreno. |
| **8. Configuración** | Preferencias de aceleración por GPU, rutas de StarNet++ e idioma. |

---
