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
  * *Curvatura de Arco (Arch Curvature):* Permite ajustar la convexidad o concavidad vertical del arco galáctico para una composición armoniosa.
* **Fotometría y Fusión:**
  * *Compensación Automática de Viñeteo:* Muestrea el cielo de fondo de la serie para modelar y compensar la caída perimétrica de luz en bordes, eliminando bandas oscuras en las uniones.
  * *Fusión Multibanda Laplaciana:* Descompone las teselas en múltiples bandas de frecuencia espacial (por defecto 5 niveles) para una transición suave y continua de iluminación sin saltos visibles.
  * *Recorte Automático Acelerado en Rust:* Encuentra y extrae el rectángulo máximo inscrito completamente cubierto de datos mediante un algoritmo nativo de programación dinámica sobre histogramas $O(H \times W)$ en menos de 2 ms, garantizando un recorte limpio y sin marcos negros en panorámicas gigapíxel.
* **Gestión de Sesiones (`.astropano`):**
  * Guarda y restaura todas las teselas cargadas, casillas de inclusión, disposición de cuadrícula y parámetros de procesado para retomar proyectos en cualquier momento.

---
