# Visor de Inspección Rápida y Descarte (Blink Viewer, Novedades v0.17.0 / v0.18.0)

AstroLoom incorpora un visor de inspección secuencial (*Blink Viewer*) diseñado para examinar y cribar a gran velocidad series temporales de capturas astronómicas (tomas RAW/TIFF para apilado, circumpolares, meteoros o eclipses):
* **Reproducción Cíclica en Bucle (Blink Loop, Novedad v0.18.0):** Reproduce la secuencia de tomas hacia delante o en ciclo continuo con velocidad seleccionable (`1`, `3`, `5` o `10 fps`, `1 fps` por defecto) y precarga asíncrona en memoria (hasta 120 fotogramas proxy) para evitar bloqueos al cambiar de foto o mover el ratón, permitiendo detectar de un vistazo nubes en movimiento, variaciones de transparencia atmosférica, trazas de satélites o saltos de montura. La casilla **Auto-Estirado (LUT)** arranca desactivada por defecto y puede activarse al inspeccionar tomas lineales oscuras.
* **Navegación Manual Ágil y Cribado con Teclado:** Utiliza las flechas de dirección (`←` / `→`) para avanzar o retroceder fotograma a fotograma, y pulsa la tecla `Espacio` para descartar o re-incluir la toma activa al instante.
* **Cronograma de Sesión y Tabla con Miniaturas (`SessionTimelineWidget` y `SeriesFilesTableWidget`, Novedad v0.18.0):** Barra de tiempo interactiva integrada que agrupa las tomas por sesiones horarias, permitiendo acotar intervalos temporales y cribar fotogramas desde la tabla con miniaturas generadas en segundo plano.
* **Métricas Estelares y Calidad en Tiempo Real (Novedad v0.18.0):** Análisis fotométrico instantáneo de cada toma mostrando en la barra lateral el valor medio de FWHM (anchura a media altura estelar), la excentricidad/redondez de estrellas, el número total de estrellas detectadas y la puntuación de calidad de fondo de cielo.
* **Inspección de Zoom y Pan Sincronizados:** Examina detalles a escala 1:1 o cualquier factor de zoom; la posición se mantiene idéntica al conmutar entre fotogramas para verificar la puntualidad y el foco de las estrellas.
* **Histograma y Estadísticas Dinámicas:** Representación gráfica en tiempo real de los canales RGB con percentiles de clipping para detectar subexposición o saturación excesiva.


---

# Atajos de Teclado y Consejos de Productividad

| Atajo | Acción |
| :--- | :--- |
| `Ctrl + S` | Guardar proyecto actual del Revelador (`.devloom`). |
| `Ctrl + Shift + S` | Guardar proyecto como... con nuevo nombre (`.devloom`). |
| `Ctrl + O` | Abrir proyecto `.devloom` o imagen base en el Revelador. |
| `Ctrl + Z` | Deshacer el último cambio de parámetros o pincel. |
| `Ctrl + Y` / `Ctrl + Shift + Z` | Rehacer la acción deshecha. |
| `Ctrl + Alt + Shift + E` | Estampar visible: fusiona la pila actual en una nueva capa ráster superior. |
| `Alt + I` | Abre el inspector flotante de metadatos FITS / EXIF / `.devloom` (`I` dentro del Visor Blink). |
| `Espacio` | Conmutar inclusión / descarte del fotograma activo en el visor Blink Viewer. |
| `←` / `→` | Fotograma anterior / siguiente en el visor Blink Viewer. |
| `J` | Alternar advertencia de recorte (Clipping: sombras azules, luces rojas). |
| `Y` / `\` | Activar / Desactivar el comparador Antes / Después (Split-View). |
| `Shift + Y` | Conmutar orientación del comparador Antes / Después (Vertical ↔ Horizontal). |
| `W` | Activar pipeta interactiva de Balance de Blancos en el lienzo. |
| `Z` | Activar / Desactivar lupa de inspección flotante con zoom dinámico. |
| `C` / `Ctrl + 1` / `Ctrl + 0` | Conmutar Zoom 1:1 nativo / Activar Zoom 1:1 / Ajustar a pantalla (Fit). |
| `M` | Conmutar modo de máscara y trazado de suelo. |
| `Espacio + Arrastre` | Moverse por la imagen (*pan*) en cualquier nivel de zoom. |
| `Ctrl + Arrastre` *(en Recorte)* | Trazar línea guía de nivelación horizontal o vertical (Regla). |
| `Rueda del Ratón` | Zoom continuo interactivo centrado en el cursor. |
| `Doble Clic en Etiqueta` | Resetea cualquier control deslizante a su valor por defecto. |
| `Doble Clic en Tirador de Capas` | Restaura la altura óptima automática de la lista de capas. |
| `Clic Derecho en Canvas` | Muestra el menú contextual de selección de herramientas. |
| `[ / ]` | Disminuir / Aumentar el tamaño del pincel de máscara. |
| `Shift + Pincel` | Conmuta temporalmente al modo goma de borrar de la máscara. |

---

> [!TIP]
> **Consejo de Oro para Revelado:** No intentes estirar la imagen al máximo en un solo paso. Realiza primero un estirado moderado con GHS (Sección 3), mitiga la luz del horizonte (Sección 2), desacopla las estrellas con StarNet++ (Sección 5), y luego dale el volumen final al polvo galáctico mediante el Glow Orton y la Claridad.
