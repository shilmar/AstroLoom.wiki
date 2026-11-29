# Módulo 7: Panorámicas (Mosaicos)

Permite ensamblar mosaicos gigantes del cielo nocturno (por ejemplo, el arco completo de la Vía Láctea de horizonte a horizonte de 180° o 360°), integrando apilado por ráfagas y cosido de alta fidelidad astronómica.

* **Modo Ráfaga / Apilado Previo por Tesela (Burst Stacking):**
  * Reduce drásticamente el ruido de cada panel antes del cosido final. Puedes definir un número fijo de tomas por tesela (2 a 10) o utilizar la detección automática por tiempo entre capturas.
  * *Soporte de Montura:*
    * **Trípode Fijo:** Alineación traslacional para promediar y limpiar ruido sin deformar el horizonte terrestre.
    * **Star Tracker:** Seguimiento sidéreo que compensa el movimiento aparente de la esfera celeste.
  * *Separación Cielo/Suelo con Auto-Máscara IA:* Desacopla automáticamente el terreno del firmamento y realiza una fusión con anti-ghosting para evitar desenfoques en vegetación u horizontes.
* **Registro Guiado por Estrellas (Star Triangle Matching):**
  * Utiliza un buscador astronómico basado en asterismos de 4 estrellas y triángulos invariantes con árbol k-d 4D nativo en Rust (`build_star_asterisms_rs`, `match_star_asterisms_rs`) resolviendo correspondencias en < 2 ms por panel ($50\times$ más rápido que SciPy), encontrando puntos de coincidencia precisos incluso en campos oscuros profundos donde algoritmos diurnos estándar (ORB/SIFT) no detectan suficiente contraste.
* **Proyección y Geometría:**
  * *Esférica:* Recomendada para grandes campos con distorsión angular acentuada y arcos de horizonte amplio.
  * *Cilíndrica:* Recomendada para panorámicas lineales con horizonte plano.
  * *Corrección de Ondulación (Wave Correction):* Nivela automáticamente la línea del horizonte.
  * *Curvatura de Arco Zero-Mesh (Arch Curvature, Novedad v0.17.2):* Algoritmo analítico nativo en Rust Rayon que deforma armónicamente el arco galáctico o el horizonte de manera continua y sin mallas poligonales, evitando artefactos angulares.
* **Fotometría y Fusión:**
  * *Compensación de Viñeteo y Ganancia In-Place en Rust (Novedad v0.17.2):* Modela la atenuación perimétrica radial (polinomio de orden 4/6) y aplica la corrección *in-place* sobre búferes compartidos, acelerando la homogeneización fotométrica de teselas.
  * *Fusión Multibanda Robusta en Rust y Límite Dinámico de RAM (v0.19.4):* Descomposición Laplaciana multinivel acelerada en Rust (`MultiBandBlenderRs`), composición cielo/suelo *in-place* (`compose_sky_ground_sdf_inplace_rs`) y selector de megapíxeles máximos del lienzo (`Auto` según la RAM disponible a ~75 MB/MP pico, topes fijos o `Sin límite`).
  * *Previsualización Rápida Borrador (Fast Draft Preview al 25%, Novedad v0.17.2):* Generación interactiva a cuarto de escala para inspeccionar el mosaico completo, validar costuras y calibrar la curvatura en pocos segundos antes de iniciar el cosido final de gigapíxeles.
  * *Recorte Automático Acelerado en Rust:* Encuentra y extrae el rectángulo máximo inscrito completamente cubierto de datos mediante un algoritmo nativo de programación dinámica sobre histogramas $O(H \times W)$ en menos de 2 ms, garantizando un recorte limpio y sin marcos negros en panorámicas gigapíxel.
* **Gestión de Sesiones (`.astropano`):**
  * Guarda y restaura todas las teselas cargadas, casillas de inclusión, disposición de cuadrícula y parámetros de procesado para retomar proyectos en cualquier momento.

---
