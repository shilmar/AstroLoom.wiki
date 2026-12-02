# Fundamentos Científicos, Algoritmos y Agradecimientos

AstroLoom integra una base de cálculo numérico rigurosa que combina algoritmos clásicos de astrofotografía, modelos de visión por computador, redes neuronales y formulaciones científicas punteras procedentes de misiones espaciales y literatura astrofísica revisada por pares. A continuación se desglosan los fundamentos matemáticos de los módulos principales y el catálogo bibliográfico de referencia.

---

### 11.1 Módulo 1: Apilador (Stacker)

* **Detección y Emparejamiento de Asterismos (Star Triangle Matching):**
  * Localiza centroides estelares mediante ajuste gaussiano bidimensional subpíxel. Para la correspondencia entre tomas, construye polígonos invariantes a rotación, escala y traslación basados en triángulos de estrellas con indexación espacial mediante árbol k-d 4D acelerado en Rust (`build_star_asterisms_rs`), resolviendo emparejamientos en menos de 2 ms incluso con estrellas deformadas por seeing.
* **Alineación No Rígida por Splines de Placa Delgada (Thin Plate Splines - TPS):**
  * Corrige la distorsión periférica causada por rotación de campo en tomas gran angular o desalineación polar del tracker. Ajusta una función de deformación elástica biparalela interpolada con kernel Lanczos de 4 lóbulos (`cv2.INTER_LANCZOS4`), eliminando aberraciones marginales en las esquinas.
* **Normalización Fotométrica Previa (Linear Fit):**
  * Para compensar variaciones de transparencia atmosférica, pasos de nubes tenues o viñeteo diferencial, se aplica un ajuste por regresión lineal en cada canal:
    $$I'_k(x, y) = a_k \cdot I_k(x, y) + b_k$$
    donde la pendiente $a_k$ iguala la dispersión fotométrica y el pedestal $b_k$ unifica el nivel de fondo respecto a la toma de referencia.
* **Integración Kappa-Sigma Adaptativa Ponderada por Calidad:**
  * Cada píxel se evalúa a lo largo del eje temporal. Se calculan la mediana y la dispersión absoluta de la mediana ($\text{MAD}$):
    $$\sigma = 1.4826 \cdot \text{MAD}$$
    Los valores que caen fuera de $[\text{mediana} - \kappa \cdot \sigma, \, \text{mediana} + \kappa \cdot \sigma]$ se rechazan (eliminando trazas de satélites y rayos cósmicos). Los píxeles supervivientes se promedian ponderando cada fotograma en proporción inversa a su dispersión estelar ($w_i = 1 / \text{FWHM}_i^2$), maximizando la nitidez y la relación señal/ruido final.
* **Fusión de Suelo Anti-Ghosting y Transición SDF:**
  * Para escenas nocturnas con paisaje terrestre, el suelo se combina mediante percentil mínimo ($P_{10}$) para suprimir elementos móviles (ramas mecidas por viento, personas). La unión con el cielo estrellado se modela mediante campos de distancia con signo (*Signed Distance Fields*, SDF), produciendo una transición continua de 5 px sin halos oscuros ni bordes dobles.

---

### 11.2 Módulo 2: Revelador (Developer)

* **Modelado y Extracción de Gradientes por Muestreo RBF 2D:**
  * Modela la contaminación lumínica caótica mediante Funciones de Base Radial multiescala evaluadas en paralelo en Rust (`fit_and_eval_rbf_proxy`). A diferencia de polinomios de bajo orden que divergen en los bordes, el RBF interpola suavemente la radiometría del cielo excluyendo estrellas y suelo con complejidad de memoria acotada.
* **Estirado Analítico MTF Invertible y GHS:**
  * **Midtone Transfer Function (MTF):** Curva de transferencia de tonos medios analítica dada por:
    $$MTF(x, m) = \frac{(m - 1) \cdot x}{(2m - 1) \cdot x - m}$$
    AstroLoom implementa su inversa matemática estricta para garantizar que la compresión y descompresión de datos lineales en etapas neuronales no altere la escala fotométrica original.
  * **Generalised Hyperbolic Stretch (GHS):** Estiramiento hiperbólico local que expande el contraste en torno a un punto de simetría $S$ con factor de estirado $D$ y protección de luces altas $b$, permitiendo levantar nebulosas tenues sin quemar los centros galácticos ni engrosar núcleos estelares.
* **Calibración Fotométrica del Color (PCC contra Gaia DR3):**
  * Realiza fotometría de apertura circular sobre las estrellas del campo y cruza los flujos observados con los colores $(BP - RP)$ del catálogo estelar espacial **Gaia DR3** de la ESA. La recta de regresión de calibración de ganancia cromática ($k_r, k_b$) se ajusta mediante el estimador no paramétrico robusto **Theil-Sen** en Rust ($O(N^2)$), insensible hasta un 29% de outliers producidos por estrellas saturadas o nebulosidad local.
* **Deconvolución Óptica Richardson-Lucy:**
  * Restauración bayesiana iterativa que des-convoluciona la función de dispersión de punto (PSF) estelar estimada, incorporando amortiguación en altas frecuencias para evitar la formación de anillos de artefacto (*ringing*).
* **Ondículas Multiescala À Trous (B3-Spline Wavelets):**
  * Descompone la imagen en escalas diádicas mediante el kernel cúbico $B_3 = \frac{1}{16}[1, 4, 6, 4, 1]$, permitiendo realzar o atenuar de forma selectiva estructuras de gas y polvo galáctico sin amplificar el grano de alta frecuencia.
* **Reducción de Ruido Neuronal NAFNet:**
  * Arquitectura sin funciones de activación no lineales (*Nonlinear Activation Free Network*) ejecutada sobre ONNX Runtime. Opera en un pipeline desacoplado que filtra el croma en espacio $YCrCb$ y preserva las altas frecuencias de luminancia ($>2.5\sigma$) para conservar la microtextura astrofísica.

---

### 11.3 Módulo 3: Eclipses (Filtros Coronales y HDR)

Durante un eclipse total de Sol, el brillo superficial de la corona decae más de seis órdenes de magnitud desde el limbo solar ($1.0 \, R_\odot$) hasta el límite del campo ($>5.0 \, R_\odot$). AstroLoom incorpora un conjunto especializado de filtros matemáticos diseñados específicamente para resolver esta enorme dinámica:

* **Centrado Subpíxel y Delimitación ROI:**
  * Localización ultrarrápida del centro del disco solar mediante momentos geométricos espaciales calculados en Rust (`center_solar_disc_rs`), delimitando una región de interés circular/elíptica que optimiza el cálculo polar.
* **Fusión HDR Coronal con Traspaso Suave (Anti-Anillos):**
  * Combina la serie de exposiciones (desde $1/4000\text{ s}$ hasta varias decenas de segundos). Para evitar saltos en la varianza del ruido en el límite de saturación de cada fotograma (que se traducen en falsos anillos concéntricos al aplicar filtros de microcontraste), la ponderación modula progresivamente la transición entre tomas adyacentes según el cociente de exposiciones $t_i / t_{i-1}$.
* **Filtros Coronales Implementados:**
  1. **Filtro Direccionable Steerable G2 (Freeman & Adelson 1991 / Weickert 1999):**
     * Evalúa el tensor de estructura local de la imagen mediante segundas derivadas gaussianas direccionables. En lugar de proyectar diferencias en ángulos fijos, orienta analíticamente la respuesta del filtro a lo largo de las líneas de inducción magnética del plasma coronal, reduciendo más de un 50% del grano aleatorio frente a filtros tangenciales convencionales.
  2. **Gradiente Rotacional de Larson–Sekanina (Larson & Sekanina 1984):**
     * Calcula la segunda derivada angular en coordenadas polares en torno al centro del Sol:
       $$\text{LS}(r, \theta) = 2\ell(r, \theta) - \ell(r, \theta + \Delta\theta) - \ell(r, \theta - \Delta\theta)$$
       con $\ell = \ln L$. El muestreo subpíxel rotado se realiza con convolución cúbica de Keys ($a = -0.5$). Incorpora un detector automático de protuberancias solares ($R/G > 1.12 \times \text{mediana}$ cromosférica) que las excluye del cálculo para impedir la generación de sombras fantasma a $\pm\Delta\theta$.
  3. **Filtro SWAP (Misión PROBA2 / ESA, Seaton et al. 2023):**
     * Normaliza la imagen dividiéndola por un fondo de mediana móvil polar a lo largo de un sector angular de $\pm 15^\circ$: $I / (F + t_0)^{c_0}$ (con $c_0 = 0.75$). Aplica compresión por raíz cuarta en el rango $[0.5, 2.0]$, generando una imagen de contraste equilibrado lista para visualización directa que desvela tanto la corona interna como las eyecciones lejanas.
  4. **WOW Edge-Aware Guiado (Auchère et al. 2023 / AEL 1.3.5):**
     * Descomposición por blanqueamiento optimizado de ondículas (*Wavelet-Optimised Whitening*). Utiliza pesos de rango obtenidos a partir de una guía sin componente bilateral para evitar la inversión de signo fotométrico en filamentos tenues y suprimir halos espurios en el limbo lunar.
  5. **NAFE - Noise Adaptive Fuzzy Equalization (Druckmüller 2013):**
     * Ecualización difusa no lineal calculada mediante convoluciones FFT en un vecindario extendido de 129 px (suma de 12 funciones gaussianas). La comparación de intensidades está regulada por una compuerta de ruido gaussiana de $12\sigma$ calibrada sobre el ruido residual de la corona exterior ($>4 \, R_\odot$).
  6. **NRGF Continuo y Robusto (Morgan, Habbal & Woo 2006):**
     * Normalización radial del gradiente mediante el cálculo de la mediana y la dispersión robusta ($1.4826 \cdot \text{MAD}$) a lo largo de anillos concéntricos continuos. Implementa encadenamiento angular (`partial_annuli='chain'`) para mantener la coherencia fotométrica cuando el limbo de la Luna o el sensor cortan parcialmente los anillos.
  7. **MGN Multiescala Invariante (Morgan & Druckmüller 2014):**
     * Normalización gaussiana multiescala en 6 bandas de frecuencia espacial, con adaptación automática a la escala del rango dinámico del flujo de entrada flotante.

---

### 11.4 Agradecimientos y Reconocimientos

El desarrollo de los módulos científicos de AstroLoom ha sido posible gracias al trabajo pionero de investigadores, astrofotógrafos y desarrolladores de código abierto de la comunidad astronómica internacional:

* **Pere Guerra Serra:**
  * Reconocimiento y agradecimiento especial a **Pere Guerra Serra**, creador y autor de la librería **Agentic Eclipse Library (AEL)** y autor del estudio y paper *"A Faithful Corona"* sobre el eclipse total de Sol del 12 de agosto de 2026. Sus investigaciones sobre la física de la corona, sus formulaciones analíticas en coordenadas polares, las recetas operativas de calibración de capas y sus métodos de preservación de la señal fotométrica real frente a la invención de contraste han servido de pilar conceptual y matemático para los módulos de eclipses solares de AstroLoom.
* **Raúl Hussein (@rahusga):**
  * Por el desarrollo de los skills de integración, automatización y protocolos de verificación operativa del ecosistema AEL.
* **Miloslav Druckmüller (Brno University of Technology):**
  * Pionero mundial indiscutible en el procesado matemático de la corona solar y eclipses totales, por sus algoritmos fundamentales NAFE, MGN y ACHF.
* **Chris Gilly (NorthWest Research Associates / University of Colorado Boulder):**
  * Por sus investigaciones en normalización radial armónica e histogramas polares locales (filtro RHEF) y sus revisiones sobre las matemáticas de filtrado coronal.
* **Martin Broser:**
  * Por el diseño del algoritmo *StarPolygonMatcher* (coincidencia de constelaciones por polígonos estelares y trigonometría esférica en OpenCV), referencia clave para el desarrollo del módulo de mosaicos y panorámicas astronómicas nocturnas.
* **Nikita Misiura:**
  * Creador de la red neuronal **StarNet / StarNet++**, herramienta de referencia para la desestelarización de astrofotografías.
* **Misiones Espaciales Hipparcos, Tycho-2 y Gaia (Agencia Espacial Europea - ESA):**
  * Por el acceso público a los catálogos astrométricos y fotométricos **Hipparcos**, **Tycho-2** y **Gaia DR3**, que sirven de base tanto para la calibración fotométrica estelar (PCC) como para los índices binarios offline (*Lite*, *Standard* y *Deep*) del motor de *Plate Solving* de AstroLoom.
* **Unión Astronómica Internacional (IAU) y Catálogo HYG (David Nash):**
  * Por la estandarización de las 88 constelaciones oficiales, la nomenclatura estelar y las compilaciones de cielo profundo que permiten proyectar y etiquetar el cielo sobre imágenes y panorámicas resueltas.
* **Equipo de Investigación de Megvii:**
  * Por la arquitectura abierta de restauración de imagen **NAFNet** (*Simple Baselines for Image Restoration*).
* **Proyecto Lensfun ([lensfun.github.io](https://lensfun.github.io/)):**
  * A la comunidad y mantenedores de **Lensfun** por su base de datos abierta de perfiles ópticos XML (licencia CC-BY-SA / LGPL) y modelos matemáticos de distorsión y aberración cromática (`ptlens`, `poly3`), integrados como respaldo y descarga directa en AstroLoom.

---

### 11.5 Referencias Bibliográficas (Papers y Publicaciones)

1. **Morgan, H., Habbal, S. R., & Woo, R. (2006).** *The Expanding Search for the Solar Corona: Normalizing Radial Gradient Filter.* Solar Physics, 236(2), 263–283.
2. **Morgan, H., & Druckmüller, M. (2014).** *Multi-scale Gaussian Normalization for Solar Image Processing.* Solar Physics, 289(8), 2945–2955.
3. **Druckmüller, M. (2013).** *A Noise Adaptive Fuzzy Equalization Method for Processing Extreme Ultraviolet Solar Images.* The Astrophysical Journal Supplement Series (ApJS), 207(2), 25.
4. **Druckmüller, M., Rušin, V., & Minarovjech, M. (2006).** *Adaptive Contrast High-pass Filter.* Contributions of the Astronomical Observatory Skalnaté Pleso, 36, 131–148.
5. **Gilly, C., & Cranmer, S. R. (2025).** *Radial Harmonic and Histogram Equalization Filter for Solar Coronal Imaging.*
6. **Auchère, F., Soubrié, É., Pelouze, C., & Buchlin, É. (2023).** *Image enhancement with wavelet-optimized whitening (WOW).* Astronomy & Astrophysics (A&A), 670, A66.
7. **Larson, S. M., & Sekanina, Z. (1984).** *Coma morphology and dust-emission pattern of periodic Comet Halley. I - High-resolution images taken at Mount Wilson in 1910.* The Astronomical Journal (AJ), 89, 571–578.
8. **Seaton, D. B., Berghmans, D., West, M. S., et al. (2023).** *The SWAP EUV Imaging Telescope on PROBA2: Image Processing and Calibration Algorithms.* Solar Physics, 298, 92.
9. **Freeman, W. T., & Adelson, E. H. (1991).** *The Design and Use of Steerable Filters.* IEEE Transactions on Pattern Analysis and Machine Intelligence (PAMI), 13(9), 891–906.
10. **Weickert, J. (1999).** *Coherence-Enhancing Diffusion of Colour Images.* Image and Vision Computing, 17(3-4), 201–212.
11. **Chen, L., Chu, X., Zhang, X., & Sun, J. (2022).** *Simple Baselines for Image Restoration.* In European Conference on Computer Vision (ECCV), pp. 17–33. Springer.
12. **He, K., Sun, J., & Tang, X. (2013).** *Guided Image Filtering.* IEEE Transactions on Pattern Analysis and Machine Intelligence, 35(6), 1397–1409.
13. **Bookstein, F. L. (1989).** *Principal Warps: Thin-Plate Splines and the Decomposition of Deformations.* IEEE Transactions on Pattern Analysis and Machine Intelligence, 11(6), 567–585.
14. **Starck, J.-L., & Murtagh, F. (2002).** *Astronomical Image and Data Analysis.* Springer-Verlag.
15. **Gaia Collaboration (Brown, A. G. A., et al.) (2023).** *Gaia Data Release 3: Summary of the content and survey properties.* Astronomy & Astrophysics, 674, A1.

---

¡Disfruta capturando y revelando el cosmos con **AstroLoom**! 🌌🔭
