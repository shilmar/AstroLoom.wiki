# Módulo 2: Revelador / Editor (Guía Detallada)

El Revelador es el corazón creativo de AstroLoom. Trabaja en tiempo real y permite deshacer/rehacer cualquier acción con `Ctrl+Z` / `Ctrl+Y`.

A continuación se detalla qué hace cada sección y cada uno de sus parámetros de forma intuitiva:

---

### Sección 1: Presets y Estilos de Revelado
Permite aplicar recetas rápidas, explorar la galería gráfica o guardar tus ajustes favoritos para usarlos en futuras sesiones.
* **Galería Visual de Tarjetas (*Cards*, Novedad v0.16.0):** Al pulsar sobre la galería de presets se abre un diálogo interactivo estilizado con tarjetas visuales, miniaturas y descripción de cada receta fotométrica (*Vía Láctea Profunda*, *Dorado Sagitario*, *Frío Nórdico*, *H-Alfa Intenso*, *Suave Natural*).
* **Modulación de Intensidad (0% a 150%):** Permite atenuar o potenciar la fuerza del preset sobre la imagen de forma continua mediante interpolación segura.
* **Guardado Seguro sin Colisión de Máscaras (v0.16.0):** Al guardar un preset personalizado, AstroLoom excluye deliberadamente las máscaras vectoriales o de pincel locales para garantizar que aplicar el preset en otra fotografía no sobreescriba ni altere las máscaras específicas del nuevo encuadre.

---

### Sección 2: Contaminación Lumínica y Gradientes
La atmósfera, la luna y los núcleos urbanos generan gradientes y cúpulas de luz brillante en el horizonte que apagan el contraste de las nebulosas y la Vía Láctea. Esta sección combina dos motores avanzados:

#### A. Extracción de Gradientes de Fondo (Muestreo RBF 2D y Superficies Polinómicas)
Permite modelar con precisión matemática la superficie del fondo cósmico y sustraerla o dividirla para lograr un cielo homogéneo, plano y libre de dominantes:

* **Modelos Disponibles:**
  * **Muestreo RBF (Puntos 2D) (Recomendado):** Interpolación multiescala bidimensional ejecutada de forma nativa en Rust (`fit_and_eval_rbf_proxy` y `apply_bg_model_fused`), similar a PixInsight DBE o GraXpert. Procesa imágenes Full-Frame de 24 MP en apenas 37 ms ($15.2\times$ más rápido que SciPy) y reduce en más de 1.3 GB el consumo de memoria RAM, modelando gradientes caóticos, asimétricos o con múltiples cúpulas urbanas.
  * **Cuadrático (Grado 2):** Ajusta una superficie parabólica analítica suave para corregir viñeteo residual o resplandores amplios.
  * **Lineal (Grado 1):** Ajusta un plano inclinado bidimensional para rampas luminosas en una dirección fija.
* **Herramientas de Muestreo Interactivo (Modo RBF):**
  * **Botón "Puntos" (Edición en Lienzo):** Activa el modo de edición interactiva directamente en el visor de imagen:
    * *Clic izquierdo:* Añadir una nueva muestra de fondo o hacer clic y arrastrar para reubicar una muestra existente.
    * *Clic derecho:* Eliminar la muestra seleccionada bajo el cursor.
  * **Botón "Rejilla Auto":** Genera automáticamente una distribución inteligente de puntos en el cielo, excluyendo de forma estricta el suelo terrestre y descartando estrellas mediante análisis estadístico por percentil bajo.
  * **Botón "Borrar":** Elimina al instante todos los puntos de muestreo activos en el lienzo.
  * **Caja Muestra (px):** Ajusta el radio de análisis (10 a 60 px) para promediar el cielo en cada ancla sin ser afectado por estrellas tenues.
  * **Modo de Corrección:**
    * *Sustracción:* Para resplandores aditivos de luz (contaminación lumínica, claridad crepuscular o brillo lunar).
    * *División:* Para gradientes ópticos multiplicativos (viñeteo o transmisión óptica desigual).
* **Botón "Auto Gradiente 1-Clic (ABE)" (Novedad v0.17.0):**
  * Inspirado en el módulo ABE (*Automatic Background Extraction*) de Seti Astro.
  * Realiza un muestreo no supervisado instantáneo en el cielo libre de estrellas y suelo, genera una rejilla inteligente de muestras y extrae la superficie de gradiente RBF con un solo clic, sin necesidad de definir puntos manuales.
* **Botón "Eliminar Gradientes":** Aplica la neutralización analítica sobre el fondo del cielo protegiendo el 100% de la silueta del terreno terrestre. La operación se integra por completo en el historial de **Deshacer (`Ctrl+Z`) y Rehacer (`Ctrl+Y`)**.

#### B. Reducción Paramétrica y Cúpula 2D de Contaminación Lumínica
Modela analíticamente cúpulas de luz urbanas situadas en el horizonte mediante superficies super-gaussianas 2D:

* **Atenuar Cúpula (%):** Deslizador principal de reducción de brillo parásito en el cielo.
* **Botón "Cúpula 2D":** Despliega los controles analíticos avanzados:
  * **Centro X / Centro Y:** Ubicación espacial del foco de la ciudad. Puedes usar el botón **"Pinchar Centro"** para hacer clic directamente sobre el punto más brillante del horizonte en el lienzo, o pulsar **"Auto-Detectar"** para análisis automático por luminancia.
  * **Ancho (W) y Alto (H):** Controlan la dispersión horizontal y el ascenso vertical de la cúpula hacia el cenit.
  * **Tinte Cromático:** Selector de fuente lumínica:
    * *Vapor de Sodio (Ámbar):* Tinte clásico de lámparas de sodio a baja/alta presión (589 nm).
    * *LED Urbano Cálido:* Alumbrado público moderno (3000K–3500K).
    * *LED Frío / Mercurio:* Iluminación comercial fría o lámparas de vapor de mercurio.
    * *Atenuación Neutra:* Atenuación pura de luminancia sin desbalance de color.
    * *Personalizado:* Muestreado directamente o elegido manualmente.
  * **Cuadradito de Color (Swatch):** Muestra en tiempo real el color de tinte actualmente activo. Haz clic sobre él para abrir el selector de color del sistema (`QColorDialog`) y ajustar o seleccionar manualmente cualquier color RGB.
  * **Botón "Muestrear Color":** Activa la pipeta interactiva en el lienzo. Al hacer clic sobre cualquier zona con resplandor, analiza el búfer lineal pre-LP y extrae el tinte espectral exacto sin artefactos de estirado.
  * **Neutralización (%):** Porcentaje de corrección cromática selectiva (0% = atenuación neutra, 100% = neutralización cromática completa).
  * **Modo (Atenuación Suave vs Sustracción Física):** *Atenuación* reduce proporcionalmente el brillo; *Sustracción* retira el flujo de fotones aditivo del resplandor de fondo.

#### C. Corrección y Curación de Manchas de Polvo del Sensor (Sensor Dust Healing)
Módulo no destructivo especializado en erradicar motas de polvo del sensor, sombras y anillos (*donuts*) en áreas lisas de cielo o fondo:
* **Sensibilidad:** Deslizador (0 a 100) que regula el umbral de detección. Valores superiores permiten capturar motas tenues o difusas en cielos crepusculares o degradados suaves.
* **Modo de Curación:**
  * *Curar (Tonal Seamless):* (Recomendado) Reconstrucción continua mediante aproximación de Poisson / convolución normalizada que iguala gradiente y tono de fondo preservando el grano.
  * *Inpainting Puro:* Reconstrucción fluida sin necesidad de zona donante mediante inpainting Navier-Stokes/Telea.
  * *Clonar (Directo):* Transferencia directa de píxeles desde el parche donante seleccionado con muestreo bilineal subpíxel.
* **Detección Automática («Auto-Detectar»):** Escanea el cielo libre descartando estrellas y texturas complejas, encontrando las motas y seleccionando de forma automática parches donantes limpios y sin colisiones.
* **Herramienta Manual en Lienzo («🎯 Colocar / Editar Manchas»):**
  * *Clic izquierdo:* Añade una nueva mota bajo el cursor o haz clic y arrastra sobre una existente para reposicionarla.
  * *Clic derecho:* Elimina la mota sobre la que se hace clic.
* **Modo de Diagnóstico («Visualizar Manchas» / Atajo `A`):**
  * Activa una vista de inspección por paso alto donde el cielo se vuelve negro y las motas de polvo brillan en blanco intenso.
  * Pulsa la tecla **`A`** en cualquier momento para alternar rápidamente entre la vista normal y la vista de diagnóstico.
  * Deslizador de umbral de visualización para ajustar la sensibilidad del diagnóstico de inspección.

---

### Sección 3: Estirado No Lineal (MTF vs GHS)
Las imágenes astronómicas apiladas salen casi negras porque la luz del espacio es muy débil. El "estirado" (stretch) amplifica esa luz tenue sin quemar las estrellas brillantes.

Puedes alternar entre dos motores:

#### Modo A: MTF Clásico (Curvas Tradicionales)
* **Medios Tonos (Midtones):** Ilumina progresivamente todo el cielo nocturno sacando la Vía Láctea de la oscuridad.
* **Sombras / Punto Negro (Shadows):** Ajusta el nivel de negro del espacio profundo para que no se vea lavado ni grisáceo.
* **Luces (Highlights):** Controla el punto blanco para evitar que las estrellas más brillantes se saturen.
* **Prot. Estrellas (% / Highlight Protection, Novedad v0.17.0):** Comprime suavemente las altas luces para evitar que los núcleos estelares colapsen a blanco plano saturado, preservando el color fotométrico original en las estrellas más brillantes.
* **Auto-Estirado MTF:** Analiza el histograma y calcula automáticamente un estirado equilibrado.

#### Modo B: GHS Hiperbólico (Generalized Hyperbolic Stretch)
Es el algoritmo más avanzado de la astrofotografía moderna. A diferencia de las curvas clásicas que inflan las estrellas, GHS enfoca todo el estirado exclusivamente en el polvo cósmico. En AstroLoom, la precomputación de la LUT de 16 bits y su proyección en paralelo se ejecutan de forma nativa en Rust (`compute_ghs_lut_rs` y `apply_ghs_stretch_rs`), garantizando previsualización instantánea a más de 60 FPS sin tirones.

* **Factor de Estirado (D):** La fuerza con la que se expande la imagen (entre 5.0 y 20.0 para empezar).
* **Punto de Simetría (SP):** **El parámetro más importante de GHS.** Determina exactamente qué brillo recibirá el máximo contraste.
  * *Consejo:* Pulsa el botón **"🎯 Cuentagotas SP"** y haz clic sobre una nube de polvo o gas de la Vía Láctea que quieras hacer estallar de detalle.
* **Protección de Luces Altas (HP):** Cuanto más alto sea este valor, más protegerá los núcleos de las estrellas para que sigan siendo pequeños puntos afilados.
* **Desplazamiento de Negros (BP):** Ancla el fondo del cielo oscuro para que el estirado no levante ruido de fondo.
* **Modo de Color (Luminancia vs RGB):**
  * *Luminancia (Recomendado):* Estira la luz sin alterar la saturación ni cambiar los tonos originales de las estrellas.
  * *RGB Enlazado:* Estira los tres canales juntos, aumentando la saturación al mismo tiempo.
* **Auto-GHS:** Configura automáticamente D, SP y BP tras una lectura estadística del cielo.

---

### Sección 4: Curvas Tonales
* **Contraste Curva S:** Aumenta la pegada de la imagen oscureciendo sutilmente los tonos medios-bajos e iluminando los medios-altos.
* **Medios Tonos:** Desplaza suavemente el centro de brillo global sin tocar los extremos de negro y blanco.

---

---

➡️ **Siguiente paso:** [[Revelador: Capas, IA y Detalle Avanzado|Revelador-Capas-y-Detalle]]
