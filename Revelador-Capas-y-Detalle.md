# Módulo 2: Revelador — Capas, IA y Detalle Avanzado

> Continuación de [[Revelador: Base, Gradientes y Estirado|Revelador-Base-y-Estirado]].

### Sección 5: StarNet++ y Fondo Nebular
Esta sección permite separar la fotografía en dos realidades independientes: el **Fondo Nebular (sin estrellas)** y las **Estrellas**.

* **Botón "Desacoplar Estrellas (StarNet++)":**
  * Ejecuta una red neuronal de inteligencia artificial que borra limpiamente todas las estrellas de la imagen dejando únicamente el polvo galáctico, las nebulosas y el cielo.
  * **Nuevo Motor Nativo ONNX con Aceleración GPU DirectML (v0.11.3):** Ya no necesitas instalar manualmente ni configurar rutas de binarios CLI externos (`starnet2.exe`). AstroLoom ejecuta el modelo `starnet2.onnx` directamente en tu tarjeta gráfica (DirectML) o CPU. Si el archivo de pesos (~131 MB) no está presente, la aplicación ofrece descargarlo e instalarlo de forma automática en un clic con barra de progreso interactiva. Si deseas usar un binario `starnet2.exe` personalizado existente, puedes seguir vinculándolo en la pestaña de Ajustes.
  * Se crean automáticamente dos capas independientes en el Gestor de Capas.
* **Presencia de Estrellas (%):**
  * Al mover este control al 50-70%, reduces el tamaño y densidad de las estrellas para que el polvo de la Vía Láctea sea el protagonista sin verse tapado por un millón de puntos blancos.
* **Bloqueo Inteligente de Controles Globales (Coherencia y Rendimiento):**
  * Una vez separadas las capas, los paneles de la izquierda de **Balance de Blancos**, **Color / Saturación** y **Estirado Tonal (MTF/GHS)** se bloquean automáticamente con insignias (`🔒 Integrado`, `🔒 En capas`, `🔒 Base fijada`). Esto previene desincronizaciones cromáticas entre el cielo y las estrellas y ahorra cálculos redundantes en cada redibujado.
  * **La Contaminación Lumínica permanece 100% libre:** Puedes seguir ajustando la cúpula de polución del horizonte en cualquier momento; el motor utiliza una caché lineal intermedia para responder en milisegundos sin recalcular el balance de color.
* **Protección Espectral en la Capa de Estrellas:**
  * En la *"⭐ Capa de Estrellas"*, los deslizadores de Temperatura y Tinte se ocultan para proteger la física cromática natural de las estrellas (índice B-V). La saturación, intensidad y filtro difusor permanecen totalmente configurables.

#### 🚀 Estirado Adaptativo RGB (Starless)
* **Botón "Estirado Adaptativo RGB":** Ubicado directamente bajo la selección de vista del panel StarNet y accesible también desde los controles de la tarjeta de capa *Fondo Nebular (Starless)*.
* **Propósito:** Aplica un estirado no lineal analítico MTF calibrado específicamente para el fondo galáctico sin estrellas. Aísla de forma matemática el cielo mediante la máscara de horizonte, evitando que las sombras oscuras del terreno o el horizonte alteren la mediana y el rango dinámico de las nebulosas.
* **Parámetros configurables en la tarjeta de capa (icono ⚙️):**
  * **Fondo Objetivo:** Nivel de brillo medio asignado al fondo cósmico tras el estirado (por defecto 15%).
  * **Corte Sombras (σ):** Nivel de corte de punto negro en unidades de dispersión estadística MAD (por defecto 2.0σ), maximizando el contraste sin empastar estructuras débiles.
  * **Saturación:** Multiplicador del canal de saturación HSV (por defecto 2.5x) para exaltar la crominancia del polvo interestelar y nebulosas de emisión.
  * **Suavizado Borde:** Radio gaussiano en píxeles (por defecto 2 px) para una transición imperceptible entre el cielo estirado y el suelo base.
  * **Canales RGB independientes:** Calcula de forma independiente las curvas de los canales R, G y B, eliminando dominantes frías o verdes del sensor y destacando la calidez dorada del núcleo galáctico.
* **Totalmente No Destructivo y Reajustable:** Compatible con `Ctrl+Z` / `Ctrl+Y`, preservando la base lineal intacta en memoria para modificar los parámetros y volver a pulsar **Estirado Adaptativo RGB** tantas veces como sea necesario.

#### Controles de Textura de Polvo Galáctico
* **Claridad Textura (Novedad v0.17.0 / unificada en v0.21.0):** Realce avanzado de textura y micro-estructuras finas mediante filtro bilateral con preservación de bordes, modulado por una máscara analítica en campana de medios tonos $4L(1-L)$ para no levantar grano en fondos oscuros ni crear halos en altas luces.
* **Dehaze (Anti-Niebla):** Retira la bruma atmosférica aumentando la profundidad visual.
* **Ondículas (Estructura):** Aumenta el relieve y la tridimensionalidad de las nubes moleculares galácticas.
* **Ondículas (Fondo):** Suaviza el grano y el ruido de alta frecuencia del fondo del cielo.
* **Contraste Nebular:** Otorga mayor fuerza y dinamismo a las nubes de gas.
* **Reducción de Ruido (Astro Denoise Multietapa):** Limpia el ruido preservando el detalle mediante filtrado bilateral en luminancia y suavizado de crominancia en espacio YCrCb. Mediante el icono de engranaje (⚙️), permite acceder a:
  * **Ruido Color (Croma):** Filtra manchas térmicas y ruido de color del sensor sin lavar los colores estelares ni los filamentos tenues.
  * **Máscara Bordes/Sombras:** Pondera la doble máscara inteligente (luminancia invertida para actuar en fondos oscuros de bajo SNR y gradiente Sobel para blindar estrellas y filamentos de contraste).
* **Supresión de Banding CMOS de Sensor (Banding Reduction):**
  * Control deslizante de reducción (0% a 100%) y selector de orientación (**Horizontal**, **Vertical** o **Ambos**).
  * Erradica las líneas y bandas fijas producidas por circuitos ADC y raíles de potencia en sensores CMOS a sensibilidades ISO elevadas, aislando el fondo y protegiendo el relieve nebular y estelar mediante separación de frecuencias 1D.
* **Reducción de Ruido por IA (NAFNet / ONNX Runtime):**
  * Motor neuronal convolucional especializado (*Nonlinear Activation Free Network*) ejecutado localmente sin dependencias en la nube.
  * Diseñado para suprimir el grano profundo en fondos estelares y paisajes nocturnos de alta sensibilidad ISO, blindando el filo de las estrellas y el micro-contraste estructural de las nebulosas.
  * En escenas con máscara de horizonte, protege el suelo terrestre (`sky_mask`) omitiendo teselas puramente de suelo para evitar lavado de texturas en el paisaje, e incluye un botón dedicado `↻` (o `Ctrl+Clic` sobre el botón de IA) para forzar el recálculo de la inferencia sin tener que volver a estirar la imagen.

#### ✨ Efecto Orton y Glow Específico para Polvo Galáctico
Crea un halo de luz celestial suave y etéreo alrededor de las partes más luminosas de la galaxia, emulando la técnica analógica inventada por Michael Orton.
* **Intensidad Glow (%):** La cantidad de resplandor que aplicas a la imagen.
* **Radio (Difusión):** El alcance del resplandor en píxeles. Un radio bajo (20-40 px) da un resplandor concentrado; un radio alto (80-120 px) produce una atmósfera cósmica envolvente.
* **Umbral Polvo:** Qué zonas tienen derecho a emitir resplandor.
  * Un valor bajo (0.05) hace que todo el polvo y nebulosas brillen.
  * Un valor más alto (0.20) reserva el efecto únicamente para el brillante centro galáctico.
  * *Importante:* El fondo oscuro del espacio queda protegido para que no se lave ni pierda negros.
* **Tinte Cromático:**
  * *Dorado Vía Láctea:* Calidez natural para el núcleo de Sagitario y Rho Ophiuchi.
  * *Azul Reflexión:* Tinte fresco para nebulosas de reflexión y cúmulos jóvenes.
  * *Rubí H-Alfa:* Tonalidad magenta-rojiza para regiones de hidrógeno ionizado.
  * *Neutro:* Sin alteración de color (monocromático).
* **Modo de Fusión:**
  * *Luz Suave (Recomendado):* Brillo aterciopelado con excelente contraste en medios tonos; **las estrellas no se oscurecen jamás**.
  * *Trama (Screen):* Velo luminoso, transparente y etéreo.
  * *Aditivo:* Resplandor directo de gran energía para efectos dramáticos.

#### 🌟 Filtro Difusor Digital y Realce de Constelaciones (Star Mist Filter)
Emula los filtros físicos de difusión estelar (como *Kenko Pro1D Pro Softon-A*, *Kase Star Diffusion* o *Lee Soft Mist*) y el realce espectral estelar de forma matemática y no destructiva:
* **Intensidad Difusor (%):** Cantidad de difusión estelar aplicada. Al 0% permanece desactivado.
* **Radio (Halo):** Diámetro óptico del halo difuso que envuelve a las estrellas (5 a 60 px).
* **Umbral de Magnitud:** Controla qué estrellas reciben el halo difusor:
  * *Valores altos (0.60 - 0.80):* El halo se restringe exclusivamente a las estrellas más brillantes de las constelaciones (Orión, Casiopea, Escorpio, Osa Mayor), haciéndolas destacar como en una carta celeste.
  * *Valores medios (0.35 - 0.50):* Añade un resplandor elegante tanto a las estrellas principales como a las de brillo intermedio.
  * *Protección de estrellas débiles:* Los millones de estrellas diminutas del fondo cósmico quedan protegidas para que permanezcan nítidas y puntuales sin formar niebla.
* **Color Espectral (%):** Recupera el color intrínseco de la estrella a partir de la periferia de su disco de Airy (tipo espectral estelar) y lo propaga por todo el halo (ej. el naranja cálido de Betelgeuse o Antares, el azul eléctrico de Rigel o Vega).
* **Modo de Fusión:**
  * *Trama (Screen - Recomendado):* Velo estelar etéreo y luminoso, libre de quemaduras o saturaciones agresivas.
  * *Luz Suave (Soft Light):* Resplandor aterciopelado con cero oscurecimiento.
  * *Aditivo (Additive):* Energía lumínica directa para una atmósfera nocturna brillante y romántica.
* *Nota:* Disponible de forma contextual al seleccionar la capa **⭐ Estrellas** en el Gestor de Capas o en el revelado general. Protege el horizonte y suelo terrestre mediante la máscara de cielo para no generar halos en luces terrestres ni relieve.

---

### Sección 5b: Deconvolución Óptica y Enfoque (Richardson-Lucy)
Restaura la resolución óptica y nitidez perdida debido a la difracción de la lente, desenfoque atmosférico (*seeing*) o aberraciones de coma/guiado, aflojando los discos estelares y recuperando micro-contraste en filamentos de polvo y nebulosa. El algoritmo iterativo y la convolución reflectiva se computan en Rust nativo (`richardson_lucy_deconv_rs`), procesando iteraciones completas con multihilo y amortiguación Bayesiana sin pausas de recolección de basura (*GC*).

* **🎯 Estimar PSF Automática de Estrellas:** Analiza automáticamente las estrellas aisladas y no saturadas de la imagen para inferir el perfil empírico de la función de dispersión de punto (PSF), determinando con precisión subpíxel el diámetro FWHM y la relación de aspecto/elipticidad.
* **Iteraciones (R-L):** Número de ciclos del algoritmo iterativo de Richardson-Lucy (0 = Desactivado, 1 a 40). Valores entre 10 y 25 proporcionan la máxima nitidez sin introducir grano.
* **FWHM (px):** Ancho a media altura de la PSF modelada (1.0 a 8.0 px). Si se calculó automáticamente con el botón de estimación, se ajusta al valor óptico exacto de tus estrellas.
* **⚙️ Opciones Avanzadas:**
  * **Antianillos (Halos):** Factor de deringing local que calcula un suelo de protección en el entorno de las estrellas más brillantes, eliminando completamente los halos oscuros de Gibbs ("donuts").
  * **Amortiguación Ruido:** Regularización bayesiana basada en la dispersión MAD (*Median Absolute Deviation*) de las altas frecuencias del sensor. Amortigua las iteraciones en áreas suaves de cielo oscuro para que el ruido de fondo no explote.
  * **Aspecto (Elipticidad) y Ángulo (°):** Modela estrellas elongadas por coma en bordes del encuadre o deriva de seguimiento/trípode fijo.
  * **Perfil PSF:** Permite alternar entre el modelo astrofísico **Moffat 2D** ($\beta=4.5$, recomendado para estrellas reales) y el perfil clásico **Gaussiano 2D**.
  * **Ámbito:** Permite enfocar *Toda la Imagen*, *Solo Estrellas* o *Solo Fondo / Nebulosa*.
  * **Solo Luminancia (Preservar color):** Aplica la deconvolución en el canal de luminancia perceptual (ITU-R BT.709) y recompone los canales de color multiplicativamente, garantizando cero aberración cromática o alteración de tonos en las estrellas.

---

### Sección 5c: Máscara de Enfoque, Nitidez y Ondículas Multiescala (USM / Wavelets, Novedades v0.16.0 / v0.17.0)
Diseñada con un flujo de trabajo profesional de detalle y complementada con descomposición frecuencial de ondículas (B3-Spline Wavelets), esta sección restituye microcontraste y acentuación espacial en texturas del suelo (rocas, árboles, montañas) y estructuras astronómicas contrastadas:

* **Cantidad (Amount, 0% a 150%):** Determina la fuerza del afilado aplicado sobre las altas frecuencias espaciales. Al `0%` el módulo permanece desactivado (`0 (Off)`).
* **Radio (Radius, 0.5 a 3.0 px):** Controla el grosor en píxeles del halo de acentuación de bordes. Para fotografía de paisaje nocturno se recomiendan valores entre `0.8 px` y `1.2 px` para obtener definición nítida sin engrosar la textura.
* **Detalle (Detail, 0% a 100%):** Regula la cantidad de altas frecuencias enfatizadas. Valores altos realzan texturas finas pero pueden amplificar el grano del sensor; valores bajos suprimen el ruido manteniendo el microcontraste en contornos limpios.
* **Máscara (Masking, 0% a 100%):** Umbralización adaptativa de gradiente de bordes. Al `0%`, el enfoque se aplica uniformemente a toda la superficie; a medida que aumentas el valor hacia `50-80%`, el enfoque se retira de áreas lisas (como el cielo oscuro homogéneo o zonas en sombra) y se concentra exclusivamente en los bordes nítidos y líneas de contraste.
* **👁️ Previsualización Interactiva Monocroma:**
  * Pulsa el botón de ojo junto al deslizador de Máscara para conmutar la visualización del lienzo a **blanco y negro puro**: las zonas blancas reciben enfoque y las zonas negras quedan completamente protegidas del grano.
  * **Atajo Ergonómico `Alt`:** Puedes mantener pulsada la tecla `Alt` mientras arrastras el deslizador de Máscara; el lienzo cambiará automáticamente a la vista de máscara de bordes en tiempo real y regresará al renderizado en color al soltar el ratón.
* **Ámbito (Scope):**
  * `Solo Suelo (Recomendado)`: Utiliza la máscara de horizonte de IA para confinar el afilado exclusivamente al paisaje terrestre, evitando que el cielo o las estrellas sufran incremento de ruido.
  * `Cielo sin Estrellas`: Aplica el enfoque a las nebulosas y polvo interestelar respetando las estrellas.
  * `Todo el Fotograma (Global)`: Aplica el afilado uniformemente a lo largo de todo el encuadre.

#### 🌊 Ondículas Multiescala (B3-Spline Wavelets, Novedad v0.17.0)
Descompone la imagen mediante la transformada de ondículas (*À Trous*) para aislar bandas espaciales de frecuencia y regular su presencia:
* **Estructura (-1.00 a +1.00):** Realza las escalas intermedias de frecuencia correspondientes a bandas de polvo interestelar y filamentos de la Vía Láctea, aportando tridimensionalidad y volumen sin engrosar el diámetro estelar ni amplificar el grano de fondo.
* **Atenuar Fondo (0% a 100%):** Regula la capa residual de frecuencia ultra-baja (pedestal y gradiente homogéneo), profundizando los negros del cielo y mejorando el contraste general del campo estelar.

---

### Sección 6: Balance de Blancos, Calibración Fotométrica (PCC) y Filtros Dual-Band
* **Temperatura (Azul ↔ Ámbar):** Corrige si la noche se ve demasiado anaranjada o excesivamente gélida.
* **Tinte (Verde ↔ Magenta):** Corrige dominantes verdosas del sensor o del *airglow* atmosférico.
* **🎯 Cuentagotas Gris Neutro:** Haz clic en una zona del cielo donde no haya estrellas ni Vía Láctea (un parche de cielo oscuro libre de nebulosas) para neutralizar la dominante de color al instante.
* **⭐ Calibración Fotométrica del Color (PCC Real contra Gaia DR3 / Locus Estelar G2V):**
  * Pulsa **«Calibración PCC (Gaia)»** para calcular la fotometría de apertura circular sobre las estrellas y ajustar las pendientes de ganancia fotométrica ($k_r, k_b$) mediante regresión robusta Theil-Sen $O(N^2)$ ejecutada en microsegundos en Rust (`fit_theil_sen_pcc_rs`), anclada al estándar solar G2V ($(BP - RP) = 0.82$), devolviendo el color físico astrofísico real de las estrellas sin alterar el fondo cósmico ni lavar nebulosas.
  * Pulsa **«Restablecer»** para regresar a ganancias unitarias neutras.

#### 🌌 Paletas Dual-Band OSC y Corrección Estelar
Diseñado para fotógrafos que disparan con filtros de doble banda estrecha ($H\alpha + [OIII]$ tipo L-eNhance, L-eXtreme, Optolong L-QFilter, Antlia, Askar) en cámaras a color (OSC / DSLR / Mirrorless), procesado en un único pipeline fusionado en Rust (`apply_dualband_pipeline_fused`):
* **Paleta OSC:**
  * *Desactivado (RGB):* Imagen en color natural.
  * *HOO Bicolor:* Mapea $H\alpha$ a rojo y $[OIII]$ a verde y azul.
  * *SHO Hubble Sintético:* Sintetiza una banda de azufre ($SII$) a partir de $H\alpha$ y genera la clásica paleta dorada y azul del telescopio espacial Hubble.
  * *Foraxx Dinámico:* Algoritmo moderno de modulación cromática no lineal entre $H\alpha$ y $[OIII]$ para contraste y dinamismo máximo.
  * *Cannistra Bicolor:* Mezcla adaptativa que realza estructuras tenues de oxígeno ionizado.
* **Boost [OIII] (0.10x - 3.00x):** Multiplica la presencia de las emisiones azul-verdosas de oxígeno $[OIII]$, habitualmente mucho más débiles que el hidrógeno $H\alpha$.
* **Recuperar Núcleos Estelares (Unclip Stars):** Devuelve la saturación y relación cromática a estrellas cuyos centros se han quemado a blanco puro, usando la información espectral de su corona.
* **Atenuar Halos Violetas (Unpurple):** Reduce la aberración cromática púrpura/magenta en torno a estrellas brillantes sin decolorar las nebulosas de emisión rojas.

---

### Sección 7: Color, Saturación e Intensidad de Nebulosa
* **Saturación Global:** Intensifica todos los colores por igual.
* **Intensidad (Vibrance):** Satura primero los tonos apagados y débiles del polvo protegiendo los colores que ya están vivos.
* **Realce de Nebulosa:** Enfatiza selectivamente las longitudes de onda del hidrógeno cósmico (rojos intensos y magentas) y los marrones cálidos del polvo interestelar.

---

### Sección 8: Tono y Exposición del Suelo
Cuando realizamos una fotografía de paisaje nocturno, el suelo terrestre suele quedar demasiado oscuro o con una temperatura de color incompatible con el cielo.
* **Exposición Suelo (EV):** Sube o baja la luz del suelo de forma independiente respecto al cielo (rango de -3.0 EV a +3.0 EV).
* **Tono / Temperatura Suelo:** Permite darle un matiz más frío o cálido al paisaje terrestre sin contaminar el cielo estrellado.
* **Supresión de Halos en Horizonte (Anti-Halo):** Algoritmo bidireccional de supresión de rebordes en la frontera tierra/cielo. Atenúa tanto halos claros sobre siluetas oscuras (percentil $P_{75}$ en suelo erosionado) como halos oscuros en el borde del cielo (mediana local anti-estrellas), e incluye suavizado cromático guiado para suavizar costuras de color sin degradar roca iluminada ni follaje fino.
* **Desplazamiento de Borde (`Desplazar Borde`):** Permite contraer o expandir la máscara (`-8` a `+8 px`) para ajustar con precisión la transición entre cielo y suelo.
* **Suavizado de Frontera (`Suavizado Frontera`) e `Inspeccionar Borde 1:1`:** Control de suavizado guiado de transición (`0` a `20 px`) sincronizado entre el panel de Suelo y su tarjeta de capa, acompañado del botón **Inspeccionar Borde 1:1** que centra automáticamente la vista `1:1` sobre la transición del horizonte para calibrar recorte y anti-halo sin perder la vista general al regresar a *Fit*.
* **Aislamiento Espacial de Filtros entre Cielo y Suelo:** Los filtros de Claridad, Textura, Enfoque, Dehaze y Orton aíslan el otro lado de la frontera antes de filtrar para evitar halos brillantes u oscuros en la línea de horizonte, preservando intacta la zona externa a la máscara.
* **Sincronización Pre-Estirado Lineal y Aislamiento de Capa:** Los ajustes de suelo operan en dos niveles rigurosamente desacoplados: ajustes físicos lineales en espacio float32 (EV lineal, sombras, reducción de ruido y supresión de halos) y ajustes tonales de capa post-estirado. Asimismo, la miniatura de la capa en el Gestor de Capas aísla estrictamente el suelo multiplicando por $(1 - \text{sky\_mask})$, eliminando sobreexposiciones parásitas provenientes del cielo.
* **Memoria de Suelo:** Si capturaste una toma durante la hora azul o con larga exposición para el suelo, AstroLoom la recuerda y mantiene sus valores de exposición calibrados.

---

### Sección 9: Gestor de Capas, Máscaras IA y Exportación PSD
El compositor multicapa de AstroLoom ofrece un flujo de composición por capas no destructivo automatizado para astrofotografía.

* **Control y Visualización Rápida de Máscara:**
  * **Botón `👁️ Ver Máscara` en la Barra Superior:** Ubicado directamente junto a `🧠 Máscara IA` y `🖌️ Máscara Suelo (M)`. Permite activar u ocultar la superposición en cualquier momento con un solo clic, sin necesidad de desplegar menús ni sub-barras.
  * **Indicador Visual Dinámico:** Cambia a **Verde Brillante (`👁️ Máscara Visible`)** cuando la superposición está proyectándose en pantalla, y a tono oscuro cuando está oculta. Sincronizado en tiempo real con la barra secundaria de trazado.
  * **Generación Limpia por Trazos:** Al calcular la máscara desde trazos (`✨ Generar`), los trazos gruesos de semillas se ocultan automáticamente, dejando visible la máscara refinada calculada.

* **Máscaras con Inteligencia Artificial:**
  * Pulsa **"Generar Máscara IA"**: el modelo neuronal detecta árboles, montañas, personas y arquitectura, creando un recorte limpio sin halos ni bordes blancos entre el cielo y la tierra.

* **Refinar Bordes por Filtro Guiado Cruzado (Guided Cross):**
  * Casilla **«Refinar Bordes (Guided Cross)»** y deslizador de **Intensidad (0% a 100%)** en la definición de cada capa de máscara.
  * Imanta de forma no destructiva los contornos de la máscara a las aristas y microestructuras reales de la escena (copas de árboles, crestas montañosas, horizontes complejos o arquitectura) utilizando la luminancia logarítmica de la fotografía como guía fotométrica continua.

* **Pila de Capas con Miniaturas Visuales Dinámicas (S / M / L):**
  - **Previsualización Fotorrealista en Vivo:** Cada fila de la lista muestra una miniatura nítida con el contenido real de la capa: las estrellas aisladas sobre fondo oscuro en la capa de estrellas, el gas y polvo galáctico a todo color en la capa *Starless*, la silueta del paisaje en la capa de suelo, y máscaras monocromáticas en capas de pincel, luminancia o color.
  - **Selector de Tamaños `[S]`, `[M]`, `[L]`:**
    - **S (Compacto):** Fila de 42 px, ideal para pantallas pequeñas o proyectos con muchas capas.
    - **M (Equilibrado):** Fila de 56 px, tamaño estándar para trabajo cómodo.
    - **L (Amplitud XL):** Fila de 74 px con miniatura de alta resolución (44×66 px en retrato / 75×50 px en apaisado) para inspeccionar núcleos estelares, bordes y detalles finos de un vistazo.
  - **Detección Automática de Orientación:** Si tu fotografía nocturna fue tomada en vertical (retrato) o en horizontal (paisaje), las miniaturas se adaptan automáticamente a la relación de aspecto real de la imagen sin recortar ni deformar la toma.

* **Ajuste de Altura Adaptativo y Tirador de Arrastre Libre:**
  - **Altura Automática Óptima:** La lista de capas calcula por defecto la altura exacta para que se vean todas tus capas sin necesidad de barras de desplazamiento internas molestas.
  - **Tirador Central de Redimensión:** Situado justo debajo de los botones de ordenar capas. Arrastra la barra con el ratón hacia abajo para expandir la lista libremente (hasta 850 px).
  - **Doble Clic para Restaurar:** Haz doble clic sobre el tirador central para volver instantáneamente a la altura automática calculada.
  - **Anti-Colapso al Cambiar de Capa:** Al seleccionar una capa con numerosos controles (como *Fondo Nebular / Starless* con sus paneles de Claridad, Efecto Orton y Glow de polvo), la lista mantiene su altura intacta sin comprimirse nunca a una sola línea.

* **Curvas Tonales Dedicadas por Capa:**
  - Despliega la **"📈 Curva Tonal de Capa"** dentro de cualquier capa (Estrellas, Starless, Suelo, Base o Ajuste local).
  - Permite modelar el contraste, realzar sombras o comprimir altas luces de forma no destructiva e independiente para ese componente específico de la imagen.
  - **Histograma Armonizado en Vivo:** El fondo de la curva muestra la distribución fotométrica real de los píxeles de esa capa concreta (después de su estirado y filtrada por su máscara espacial), lo que te permite colocar los nodos de control exactamente donde reside la información que deseas modular.

* **Máscaras de Rango de Color (HSV) con Pipeta Muestreadora:**
  - **🎯 Muestrear Color en Imagen:** En las capas de tipo Color, activa la pipeta interactiva y pincha directamente sobre el lienzo (nebulosas de emisión H-Alfa, OIII, cúpulas de sodio o airglow).
  - El sistema calcula de forma instantánea el Matiz (Hue de 0° a 360°) y el umbral de saturación mínima a partir de la muestra en pantalla, activando automáticamente la previsualización de la máscara en rojo rubí.
  - También dispones de presets astronómicos rápidos: 🔴 H-Alfa (0°), 🔵 OIII (190°), 🟠 Sodio (38°) y 🟢 Airglow (115°).

* **Herramientas de Pincel (Acelerado en Rust y Dirty-Rects en v0.15.1):**
  - **Pintado y Borrado Continuo sin Lag:** Pinta manualmente sobre la máscara de capa con respuesta instantánea a 60–144 FPS. El kernel nativo `stamp_brush_stroke_rs` calcula cápsulas continuas interpoladas (polinomio Hermite) entre muestras de ratón, acumulando opacidad por flujo (*flow*) de forma natural.
  - **Actualización Selectiva por Rectángulos Sucios (*Dirty-Rects*):** El lienzo solo repinta el área modificada por la punta del pincel sobre un búfer RGBA persistente, eliminando la creación de imágenes completas en memoria y permitiendo trazos fluidos en imágenes 4K u 8K.
  - **Caché Multinivel de Mipmaps:** Las máscaras de pincel generan representaciones de resolución intermedia (`preview` ≤1600 px y `draft` ≤800 px) de forma perezosa con control de versiones para evitar recalculaciones durante el arrastre de deslizadores.
  - **Atajos Ergonómicos:** Ajusta el radio con `[` y `]`, varía el tamaño con la rueda del ratón manteniendo pulsado, o conmuta temporalmente a modo goma de borrar manteniendo pulsado `Shift`.
  - **Inicialización desde Cielo / Suelo (`+ Máscara Suelo` / `+ Máscara Cielo`):** También puedes generar la máscara inicial de una capa de pincel a partir del horizonte de la escena (o detectándolo con IA) y refinarla después pintando o borrando manualmente.
* **Máscaras Vectoriales Analíticas en el Lienzo (Novedad v0.15.0):**
  - **Filtro Graduado Lineal (Lineal):** Diseñado para corregir o matizar gradientes de contaminación lumínica, viñeteo asimétrico o brillo crepuscular.
    - Se evalúa de manera continua y analítica mediante kernels Rust Rayon (`compute_linear_gradient_rs`).
    - **Manipulador Directo en Pantalla (Gizmo):** Haz clic y arrastra directamente sobre el lienzo para orientar la línea de inicio y fin, desplazar la posición o ajustar el punto medio de transición.
    - **Perfiles de Degradado:** Permite alternar entre curva suave *Smoothstep (Hermite)*, respuesta *Lineal*, caída *Exponencial* o degradado simétrico *Reflejado*.
  - **Filtro Graduado Radial / Elíptico (Radial):** Diseñado para centrarse en objetos celestes específicos (núcleo de la Vía Láctea, Galaxia de Andrómeda, nebulosas de emisión o cúmulos estelares).
    - Permite definir de forma interactiva el centro, radio horizontal ($R_x$), radio vertical ($R_y$), ángulo de rotación libre y suavizado periférico (*feather*), tanto en vista *Ajustar (Fit)* como en **Zoom `1:1`** (manteniendo `Ctrl` al arrastrar un tirador cardinal para conservar un círculo perfecto en píxeles).
    - Evaluado analíticamente en Rust Rayon (`compute_radial_gradient_rs`) con previsualización fluida a 60 FPS sin asignaciones de memoria intermedias y sincronización bidireccional con los deslizadores del panel y la opción **Previsualizar Máscara en Lienzo** (superposición en rojo rubí).
  - **Máscara de Capa de Recorte en Capas de Ajuste (Radial, Lineal, Luminancia y Color):**
    - Además de las capas ráster y de estrellas, las capas de **Gradiente Radial**, **Gradiente Lineal**, **Luminancia** y **Color HSV** admiten una segunda **Máscara de Capa** pintable para restringir el ajuste solo a una parte de la imagen (por ejemplo, crear una máscara radial o de luminancia y borrarla con el pincel sobre el suelo o sobre un objeto concreto). Activa **Previsualizar Máscara en Lienzo** (o haz doble clic en la miniatura de la capa) para visualizar en rojo rubí la máscara espacial activa directamente sobre el visor, incluida la **Capa de Estrellas**.
    - **Doble Miniatura:** La miniatura izquierda representa la selección base (clic para ajustar parámetros de luminancia/color o arrastrar el gizmo vectorial del radial/lineal; su casilla *Invertir* invierte la selección base) y la miniatura derecha (`+ M`) gestiona la máscara de recorte (clic para añadirla/pintar, desactivando temporalmente el gizmo mientras usas el pincel).
    - Usa **`+ Revelar Todo`** (para borrar zonas puntuales), **`+ Ocultar Todo`** (para pintar dónde actúa), **`+ Máscara Suelo`** / **`+ Máscara Cielo`** o **`Quitar Máscara`** desde el panel de definición de máscara; la exportación PSD exporta automáticamente la máscara combinada resultante.
  - **Restricción Espacial Automática (`Limitar a:` — Edge-Snapping al Suelo/Cielo):**
    - En el panel de definición de máscara de capas de **Pincel**, **Luminancia**, **Color HSV**, **Gradiente Lineal**, **Gradiente Radial**, **Ráster** y **Estrellas**, puedes elegir la restricción espacial en el selector **«Limitar a:»**:
      - `Sin límite (Toda la escena)`: Afecta a toda la escena de borde a borde.
      - `Imantar / Solo Cielo`: La máscara se intersecta automáticamente con la segmentación de horizonte de IA, afectando exclusivamente a la bóveda celeste sin tocar el terreno.
      - `Imantar / Solo Suelo`: La máscara se restringe exclusivamente al paisaje terrestre, evitando desbordarse hacia las estrellas.

* **Transformación Espacial 2D y Capas Ráster Externas (Novedad v0.15.0):**
  - **Importación de Capas Ráster:** Pulsa el botón **«+ Ráster»** para cargar cualquier imagen externa astronómica o procesada (TIFF, FITS, PNG o JPG) directamente como una nueva capa independiente en la pila.
  - **Herramienta de Mover y Transformar (`M`):**
    - Activa el modo de transformación para reposicionar capas ráster directamente en el lienzo.
    - Arrastra con el ratón para desplazar la capa (`offset_x`, `offset_y`).
    - Usa la rueda del ratón sobre la capa para ampliar o reducir su escala en incrementos suaves (`scale_x`, `scale_y`).
    - Ajusta numéricamente la rotación angular libre (-180° a +180°) desde el panel de la capa.
  - **Miniatura Dual Interactiva:**
    - Las capas ráster presentan dos miniaturas diferenciadas: la miniatura de la **Imagen** (izquierda) y la miniatura de la **Máscara de Capa** (derecha).
    - Haz clic en la miniatura de la imagen para ajustar parámetros tonales, curvas, traslación y escala.
    - Haz clic en la miniatura de la máscara para pintar con el pincel espacial, invertirla o aplicar/sustituir rápidamente una máscara **`+ Máscara Suelo`** o **`+ Máscara Cielo`** (disponibles incluso cuando la capa ya tiene una máscara creada).
  - **Fluidez y Modo Borrador (Draft Mipmaps):**
    - Durante la manipulación y arrastre en el lienzo, AstroLoom conmuta de forma automática a pirámides de mipmaps de alta velocidad (≤1000 px) y activa una caché incremental de subcomposición $O(1)$, garantizando una tasa de refresco constante de 60 a 144 FPS sin congelamientos de la interfaz.

* **Gestor Avanzado de Presets con Modulación de Intensidad y Capas Preparadas (v0.15.0 / v0.19.4):**
  - Abre el diálogo interactivo de presets de revelado (`DeveloperPreset v1.2`) desde el botón de la barra superior.
  - **Presets Adaptativos y Capas Preparadas (v0.19.4 / v0.23+):** Al guardar un preset puedes elegir qué bloques incluir (*Tono y Suelo*, *Color*, *Estrellas y Detalles*), activar **Auto-MTF si es lineal** y adjuntar capas de máscara preparadas sin sobrescribir las máscaras locales del usuario. De fábrica se incluyen 4 presets adaptativos v1.2: *Vía Láctea Adaptativa (Banda Reflejada)*, *Núcleo Sagitario Dorado*, *Paisaje Nocturno Equilibrado* (sin requerir StarNet++) y *Vía Láctea Invernal / Cygnus*.
  - **Galería Visual de Tarjetas (*Cards*, v0.16.0):** Visualización interactiva y limpia mediante tarjetas gráficas estilizadas con previsualización para una selección intuitiva.
  - **Guardado Seguro sin Máscaras (v0.16.0):** Los presets guardados omiten automáticamente las máscaras locales de pincel o vectoriales de usuario para no alterar ni sobreescribir las máscaras propias de la fotografía receptora.
  - **Deslizador de Intensidad (0% a 150%):** Permite modular la fuerza del preset de forma continua mediante interpolación lineal segura (*lerp*):
    - Al `100%`: Aplica exactamente la receta fotométrica del preset.
    - Al `50%`: Aplica una versión sutil y atenuada a la mitad del efecto sobre tu imagen actual.
    - Al `150%`: Intensifica el efecto respetando estrictamente los límites físicos de los deslizadores.
  - **Inferencia Automática de Requisitos:** El gestor detecta e indica mediante insignias si un preset requiere separación de estrellas con StarNet++ o máscara de horizonte cielo/suelo.
  - **Filtro de Ámbito:** Selecciona si deseas aplicar la receta completa (`Todo`), únicamente el `Color y Balance de Blancos`, el `Contraste y Curvas` o los `Detalles y Reducción de Ruido`.

* **AI Denoise NAFNet Multiescala y Preservación Lineal (Novedad v0.15.0):**
  - **Reducción de Ruido Cromático Multiescala:** Ejecuta un pipeline desacoplado en dos pasadas (escala nativa 1.0x para luminancia y detalle fino; escala reducida 0.5x en espacio YCrCb para croma), erradicando manchas térmicas y grano de color sin destruir la microtextura estelar.
  - **Estirado Analítico MTF Dinámico Invertible:** Para tomas en espacio lineal, AstroLoom calcula automáticamente una curva MTF óptima para situar la información en la zona de máxima respuesta de la red neuronal NAFNet, y posteriormente invierte analíticamente la curva (`_apply_inv_mtf`) preservando con rigor el 100% de la fotometría astronómica de partida.
  - **Modulación por Máscara de Cielo y Microdetalles:** Ajusta la potencia del filtrado independientemente en cielo y suelo, e incorpora un paso de protección de altas frecuencias ($>2.5\sigma$) para evitar que los núcleos estelares o filamentos de nebulosas pierdan nitidez.
  - **Caché de Sesiones ONNX y Soporte `width64`:** Reutiliza sesiones en memoria entre ejecuciones evitando retardos de carga y añade soporte nativo para pesos NAFNet de 64 canales de ancho.

* **Capas Nativas:**
  - **🌌 Fondo Nebular:** Ajusta selectivamente el polvo de la Vía Láctea e integra los controles de Estirado Adaptativo RGB, Claridad, Dehaze, Ondículas y Reducción de Ruido multietapa.
  - **⭐ Estrellas:** Ajusta el brillo, nitidez o saturación de las estrellas y los efectos de difusión estelar, con soporte opcional de máscara de pincel u horizonte integrable en la exportación PSD.
  - **🏞️ Suelo:** Ajusta el paisaje terrestre (exposición, balance de blancos, contraste y curvas tonales locales).
  - **🎨 Capa Ráster / Filtros Coronales:** Aloja imágenes y filtros astronómicos procesados de forma independiente (como la pila multicapa de eclipses solares o imágenes externas importadas). Destacadas con temática ámbar (`#ff9800`) en la lista de capas.
    - **Selector de Modo de Fusión (Blend Mode):** Permite elegir entre `Normal`, `Trama (Screen)`, `Luminosidad (Luminosity)`, `Luz Suave (Soft Light)`, `Superponer (Overlay)` y `Multiplicar (Multiply)`, acelerados en paralelo con Rust Rayon.
    - **Máscara de Pincel Espacial Integrada:** Puedes pintar o borrar sobre la capa ráster con el pincel interactivo (`[ / ]` para tamaño, `Shift` para borrar) para aplicar el filtro coronal exclusivamente en las regiones de interés (por ejemplo, protegiendo las protuberancias o aislando los streamers exteriores).
    - **Ajustes y Curvas Dedicadas:** Cada capa ráster cuenta con sus propios controles tonales (EV, contraste, sombras, luces, balance) y su propia curva spline LUT independiente.
* **Capas de Ajuste Personalizadas:** Crea capas locales para iluminar un árbol, apagar una farola o dar volumen a una nube.
* **Orden de Pila y Bloqueo de Fondo (Revelador v2):** En sesiones nuevas (y proyectos migrados a v2), las capas se evalúan siempre de **abajo hacia arriba** (coincidiendo con la lista visual, la vista previa de máscaras y la exportación PSD). Además, las capas base (`Fondo Base` / `Fondo Nebular (Starless)`) quedan ancladas al fondo de la pila para evitar que capas de ajuste o ráster queden por debajo.
* **Estampar Visible (`Ctrl + Alt + Shift + E`):** Fusiona el resultado actual de la pila (a resolución nativa) en una nueva capa ráster superior sin eliminar las capas originales, ideal para aplicar procesos destructivos o máscaras sobre la mezcla conservando el historial editable.
* **Auto-STF no Destructivo en la Barra del Lienzo:** El botón **`Auto-STF`** aplica un estirado automático MTF solo en pantalla para inspeccionar tomas FITS/RAW lineales (en vista Fit, Zoom 1:1 y comparador Antes/Después) sin tocar deslizadores, historial ni exportación; se desactiva al pulsar de nuevo o al realizar cualquier ajuste real de revelado.
* **Inspector Flotante FITS / EXIF / `.devloom`:** Disponible sin decodificar la imagen desde el **Revelador** (botón **`Info`** o **`Alt + I`**, con conmutador entre la imagen origen y el manifiesto `.devloom`), el **Apilador** (botón **`Info / FITS`** para la pestaña activa: `Lights`, `Darks`, `Flats`, `Bias` o `Suelo`) y el **Visor Blink** (botón **`Info / FITS`** o tecla **`I`**). Incluye tira resumen con claves clave (`EXPTIME`, `GAIN`, `CCD-TEMP`, `FILTER`, `DATE-OBS`, `RA`/`DEC`, ISO/apertura/focal), filtro instantáneo y botón **Copiar**.
* **Exportación Profesional y Redes Sociales (Novedad v0.18.0):**
  - **Botón de Exportación Unificado (`ExportButton`):** Disponible de manera consistente en todos los módulos creativos (Revelador, Eclipses HDR, Eclipses Collage, Startrails, Meteoros y Panorámicas). Al pulsar sobre el icono principal ejecuta la exportación por defecto, y mediante su flecha desplegable permite elegir entre:
    - *Exportación Maestra:* Archivo TIFF de 16 bits sin pérdidas o proyecto PSD multicapa con máscaras reales editables.
    - *Exportar para Web y Redes Sociales...:* Abre el nuevo diálogo optimizador interactivo (`WebExportDialog`).
  - **Diálogo de Exportación Web y Redes Sociales (`WebExportDialog`, Novedad v0.18.0):**
    - **Presets de Resolución y Reescalado sin Interpolación:** Ajusta al instante el tamaño de salida manteniendo la relación de aspecto:
      - *Original (100%):* Mantiene la resolución nativa completa.
      - *50% sin interpolación (2×2) y 25% sin interpolación (4×4):* Reducción mediante promediado exacto de bloques `2×2` o `4×4` sin interpolación cruzada entre vecinos ni *ringing* en estrellas puntuales (en recortes no divisibles entre 2 o 4, descarta hasta 1–3 px del borde derecho/inferior).
      - *4K UHD ($3840\text{ px}$ lado largo)*, *Web / Portfolio ($2048\text{ px}$ lado largo, por defecto)*, *Full HD ($1920\text{ px}$ lado largo)*, *Instagram / Vertical ($1350\text{ px}$ lado largo)* y *Personalizado...*: Reescalado Lanczos de alta fidelidad (o *binning* exacto si la resolución coincide con un factor entero `2×` o `4×`).
    - **Conversión de Espacio de Color sRGB:** Transforma matemáticamente el espacio lineal de 32 bits al perfil estándar internacional sRGB, evitando que los colores y la saturación se apaguen o distorsionen al subir la foto a plataformas web y aplicaciones móviles.
    - **Máscara de Enfoque Adaptativa (USM Post-Escalado):** Compensa la suavización natural generada por el algoritmo de reducción de resolución mediante un filtro de nitidez adaptativo con controles de *Cantidad* y *Radio*, resaltando estrellas puntuales y detalles nebulares sin producir halos.
    - **Firmas y Marcas de Agua:** Permite estampar texto de copyright o un logotipo PNG transparente con posicionamiento en 9 cuadrantes (esquinas, centros y bordes), control de escala porcentual y deslizador de opacidad (transparencia).
    - **Control Fino de Compresión JPEG / WebP:** Deslizador de calidad porcentual que calcula y muestra en tiempo real una estimación exacta del peso del archivo en disco (KB/MB) antes de guardarlo (o de ambos archivos en modo carrusel).
    - **Comparativa / Redes (Antes/Después y Carrusel):** Permite exportar en un clic sin pasar por otro editor:
      - *Modos de salida:* **Imagen única (Normal)**, **Imagen partida 50/50 (Vertical u Horizontal)** con línea divisoria opcional, y **Carrusel de 2 imágenes** (genera dos archivos consecutivos con sufijos y exactamente las mismas dimensiones, enfoque, calidad y perfil sRGB).
      - *Fuentes de comparación:* **Foto limpia vs Anotaciones (Plate Solver)** (cuando existen constelaciones/estrellas/Messier en el Revelador o Panorámicas), **Sin revelar (Base lineal) vs Revelado** (en el Revelador) y **Toma única externa** (permite elegir un RAW, FITS, TIFF, PNG o JPEG como imagen «Antes», aplicando auto-estirado si es lineal).
  - **TIFF 16-bit:** Para impresión o archivo maestro de máxima calidad.
  - **PSD Multicapa:** Exporta el proyecto completo conservando cada capa separada (Cielo, Suelo, Estrellas, Fondo Nebular, Capas Ráster con transformaciones afines espaciales 2D y Capas de Ajuste) y **con sus máscaras de capa reales y editables**, listas para continuar trabajando en cualquier editor compatible con PSD sin perder nada.

---

### Sección 10: Guardado y Gestión de Proyectos (.devloom)
AstroLoom permite congelar y reanudar todo tu flujo de trabajo en cualquier momento sin perder precisión ni calidad fotométrica.

* **¿Qué es un archivo `.devloom`?**
  * Es un contenedor comprimido (ZIP estándar) autocontenido que almacena el archivo `project.json` con todos los parámetros de revelado (deslizadores de exposición, contraste, GHS, balances, MTF, curvas tonales splines, versión de pipeline de composición `pipeline_version`), las máscaras espaciales de ajuste local y las capas ráster de filtros coronales en formato **PNG de 16 bits sin pérdida** (`uint16`) dentro de la carpeta `rasters/`.
* **Compatibilidad y Migración de Proyectos Antiguos (v1 → v2):**
  * Los archivos `.devloom` creados antes de la versión 2 se abren automáticamente en modo legado (`v1`, orden *top-down* cuando no hay capas de imagen) para respetar su aspecto original. Al abrir uno, aparece el botón **`Migrar a Revelador v2 (orden inferior→superior)...`** en el Gestor de Capas: al pulsarlo muestra un aviso de confirmación sobre posibles cambios visuales, permite probar el resultado al instante, revertirlo con `Ctrl + Z` y guardar el proyecto solo si te convence.
* **Empaquetado de Capas StarNet:**
  * Si desacoplaste las estrellas con StarNet++, AstroLoom guarda dentro del `.devloom` las capas de *Fondo Nebular* y *Estrellas* en formato **TIFF comprimido de 16 bits** (`uint16`). Al reabrir el proyecto, tus capas separadas estarán listas inmediatamente sin necesidad de volver a ejecutar la red neuronal.
* **Incrustación Automática de Base en Temporales de Transferencia:**
  * Al guardar un `.devloom` que proviene de una exportación temporal de **Eclipse** (HDR/Collage), **Startrails**, **Meteoros** o **Panorámica** (así como de una imagen recortada o que ya tenía base incrustada), AstroLoom guarda la imagen base dentro del propio contenedor (`base/cropped_base.png`, PNG de 16 bits) para que futuras regeneraciones o limpiezas de `%TEMP%` no rompan la sesión. Al abrirlo, usa directamente esa base incrustada sin depender del TIFF externo (aumentando el tamaño del `.devloom`, especialmente en panorámicas grandes). Las imágenes propias del **Apilador** siguen referenciándose externamente salvo recorte o StarNet++.
* **Flujo de Trabajo y Atajos:**
  * **Guardar Proyecto (`Ctrl + S`):** Si el proyecto ya fue guardado previamente, sobrescribe los cambios de forma instantánea. Si es la primera vez, abre el diálogo para elegir ubicación y nombre.
  * **Guardar Como... (`Ctrl + Shift + S`):** Guarda una copia independiente del proyecto con otro nombre o en otra carpeta.
  * **Abrir Proyecto (`Ctrl + O`):** Permite seleccionar tanto archivos `.devloom` como imágenes astronómicas individuales (TIFF, FITS, PNG, JPG).
  * **Arrastrar y Soltar (Drag & Drop):** Puedes soltar cualquier archivo `.devloom` directamente sobre el lienzo del Revelador para cargarlo de inmediato.
* **Barra de Progreso y Reporte Paso a Paso:**
  * Las operaciones de guardado y apertura muestran un diálogo de progreso modal interactivo (`QProgressDialog`) y notifican cada etapa en el Registro de Actividad (empaquetado de capas, compresión de máscaras de 16 bits, verificación de integridad).
* **Protección contra Pérdida de Trabajo:**
  * Cuando realizas cambios en los controles o capas, el título de la ventana muestra un asterisco (`*`) indicando cambios pendientes. Si intentas abrir otro archivo o enviar una nueva imagen desde otro módulo (Apilador, Eclipses HDR/Collage, Startrails, Meteoros o Panorámicas) con cambios sin guardar, AstroLoom te preguntará qué hacer antes de continuar (y si el proyecto actual ya está guardado, lo reemplazará en silencio).
  * Toda imagen enviada desde otro módulo se abre como un proyecto nuevo (`Proyecto: Sin guardar *`), de modo que al pulsar `Ctrl + S` tendrás que asignarle un nombre nuevo y, si intentas cerrar sin guardarlo, recibirás un aviso.
* **Asistente de Re-vinculación de Imágenes Base:**
  * Si la imagen base original fue movida a otra carpeta o disco, AstroLoom detecta la ausencia y te muestra un diálogo con el **nombre exacto del archivo que busca**, permitiéndote localizarlo con un solo clic y continuar trabajando sin inconvenientes.
* **Historial Visual y Salto Multi-Paso (`Historial` encima del Histograma):**
  * En el panel derecho, justo encima del **Histograma RGB en Vivo**, dispones de la sección colapsable **`Historial`** (cerrada por defecto). Al desplegarla muestra cronológicamente el punto inicial, cada operación realizada con su nombre descriptivo, el **estado actual (`●`)** y en cursiva atenuada los pasos deshechos que aún puedes rehacer.
  * Los ajustes consecutivos sobre un mismo parámetro deslizante se agrupan en un solo paso para mantener el historial limpio.
  * Selecciona cualquier paso anterior o futuro en la lista y pulsa **`Deshacer N pasos hasta aquí`** / **`Rehacer N pasos hasta aquí`** (o haz **doble clic** sobre la fila) para saltar varios pasos de golpe. Si realizas una nueva edición tras retroceder, se descartan los pasos futuros posteriores a ese punto.
* **Historial Limpio:**
  * Al abrir un proyecto `.devloom`, el historial de Deshacer / Rehacer (`Ctrl+Z` / `Ctrl+Y`) se reinicia tomando el estado del proyecto como punto de partida base, evitando saltar accidentalmente a imágenes de sesiones anteriores.

---
