# Visor de Inspección Rápida y Descarte (Blink Viewer, Novedad v0.17.0)

AstroLoom incorpora un visor de inspección secuencial (*Blink Viewer*) diseñado para examinar y cribar a gran velocidad series temporales de capturas astronómicas (tomas RAW/TIFF para apilado, circumpolares, meteoros o eclipses):
* **Reproducción Automática (Blink):** Reproduce la secuencia de tomas hacia delante o hacia atrás con velocidad regulable en fotogramas por segundo (FPS), permitiendo detectar de un vistazo nubes en movimiento, variaciones de transparencia atmosférica, trazas de satélites o saltos en el seguimiento de la montura.
* **Navegación Manual por Teclado:** Utiliza las flechas de dirección para avanzar o retroceder fotograma a fotograma al instante.
* **Inspección de Zoom y Pan Sincronizados:** Examina detalles a escala 1:1 o cualquier factor de zoom; la posición se mantiene idéntica al conmutar entre fotogramas para verificar la puntualidad de las estrellas.
* **Marcado y Cribado de Tomas:** Marca o desmarca rápidamente fotogramas defectuosos con desenfoque, viento o tráfico aéreo para excluirlos del flujo de procesado.

---

---

# Atajos de Teclado y Consejos de Productividad

| Atajo | Acción |
| :--- | :--- |
| `Ctrl + S` | Guardar proyecto actual del Revelador (`.devloom`). |
| `Ctrl + Shift + S` | Guardar proyecto como... con nuevo nombre (`.devloom`). |
| `Ctrl + O` | Abrir proyecto `.devloom` o imagen base en el Revelador. |
| `Ctrl + Z` | Deshacer el último cambio de parámetros o pincel. |
| `Ctrl + Y` / `Ctrl + Shift + Z` | Rehacer la acción deshecha. |
| `J` | Alternar advertencia de recorte (Clipping: sombras azules, luces rojas). |
| `Y` | Activar / Desactivar el comparador Antes / Después (Split-View). |
| `Shift + Y` | Conmutar orientación del comparador Antes / Después (Vertical ↔ Horizontal). |
| `W` | Activar pipeta interactiva de Balance de Blancos en el lienzo. |
| `Z` | Activar / Desactivar lupa de inspección flotante con zoom dinámico. |
| `C` | Conmutar Zoom 1:1 nativo (100% de píxeles reales) / Ajustar a pantalla (Fit). |
| `M` | Conmutar modo de máscara y trazado de suelo. |
| `Espacio + Arrastre` | Moverse por la imagen (*pan*) en cualquier nivel de zoom. |
| `Rueda del Ratón` | Zoom continuo interactivo centrado en el cursor. |
| `Doble Clic en Etiqueta` | Resetea cualquier control deslizante a su valor por defecto. |
| `Doble Clic en Tirador de Capas` | Restaura la altura óptima automática de la lista de capas. |
| `Clic Derecho en Canvas` | Muestra el menú contextual de selección de herramientas. |
| `[ / ]` | Disminuir / Aumentar el tamaño del pincel de máscara. |
| `Shift + Pincel` | Conmuta temporalmente al modo goma de borrar de la máscara. |

---

> [!TIP]
> **Consejo de Oro para Revelado:** No intentes estirar la imagen al máximo en un solo paso. Realiza primero un estirado moderado con GHS (Sección 3), mitiga la luz del horizonte (Sección 2), desacopla las estrellas con StarNet++ (Sección 5), y luego dale el volumen final al polvo galáctico mediante el Glow Orton y la Claridad.

¡Disfruta capturando y revelando el cosmos con **AstroLoom**! 🌌🔭
