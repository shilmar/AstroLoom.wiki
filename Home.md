# 📖 Manual de Usuario de AstroLoom

Bienvenido a la guía oficial de **AstroLoom**, una suite integral diseñada específicamente para la captura, apilado y revelado de astrofotografía de paisaje (Nightscapes), cielo profundo de campo amplio y eventos astronómicos.

Este manual ha sido redactado pensando en fotógrafos y aficionados: **sin fórmulas matemáticas complejas ni jerga técnica innecesaria**, explicando qué hace cada botón, para qué sirve cada control deslizante y cuál es el flujo de trabajo paso a paso más eficiente para lograr resultados espectaculares.


---

## 1. Filosofía y Módulos de la Aplicación

### 🚀 Arranque Rápido en Windows (`astroloom.bat`)
Para iniciar AstroLoom en Windows de la manera más cómoda y sin ventanas negras de consola en segundo plano, haz **doble clic sobre el archivo `astroloom.bat`** en la carpeta principal de la aplicación:
* El lanzador detecta automáticamente si existe un entorno virtual local (`.venv` o `venv`) y arranca la interfaz usando `pythonw.exe`.
* Si no hay entorno virtual, recurre automáticamente a la instalación de Python del sistema.
* En entornos Linux/macOS o desde la terminal, puedes iniciar la suite ejecutando `./astroloom.sh` (o directamente `python run_app.py`).

### 🐞 Modo Diagnóstico y Depuración en Windows (`astroloom_debug.bat`, Novedad v0.18.0)
Si experimentas problemas técnicos, deseas reportar una incidencia o necesitas inspeccionar la traza completa de consola:
* Haz **doble clic sobre `astroloom_debug.bat`** en la carpeta principal del proyecto.
* Activa automáticamente `ASTROLOOM_DEBUG=1` y lanza AstroLoom manteniendo una ventana de consola secundaria activa donde se muestran en tiempo real las trazas completas (*stack traces*), eventos de inicialización de GPU DirectML y registros de `LogHub` (guardados también en `logs\astroloom.log` y `logs\crash.log` dentro de la carpeta de la aplicación, o en `%LOCALAPPDATA%\AstroLoom\logs` como respaldo si es de solo lectura).
* En caso de cierre o excepción inesperada, la ventana no se cerrará automáticamente, permitiéndote copiar el diagnóstico o capturar la pantalla.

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
| **8. Visor** | Visor rápido multi-formato y `.devloom`, tabla filtrable de metadatos, estirado STF en GPU y comparador A/B sincronizado. |
| **9. Configuración** | Idioma (ES/EN), rutas portables/migración, aceleración GPU, proxy de descargas, modelos IA y modo offline. |


---

## 2. Flujo de Trabajo Recomendado (Paso a Paso)

Para obtener el máximo partido de tus fotografías nocturnas, sigue este orden recomendado:

```mermaid
flowchart TD
    A["1. Captura de tomas en cámara (RAW)"] --> B["2. Apilador: Cargar Lights, Darks, Flats y Suelo"]
    B --> C["3. Generar Máscara IA y Apilar (Reducción de Ruido)"]
    C --> D["4. Enviar al Revelador / Editor"]
    D --> E["5. Mitigar Contaminación Lumínica (Sección 2)"]
    E --> F["6. Estirado Hiperbólico GHS (Sección 3: revelar Vía Láctea)"]
    F --> G["7. Desacoplar Estrellas con StarNet++ (Sección 5)"]
    G --> H["8. Procesar Fondo Nebular: Micro-contraste y Glow Orton"]
    H --> I["9. Ajustar Presencia de Estrellas (controlar tamaño)"]
    I --> J["10. Balance de Blancos y Color (Secciones 6 y 7)"]
    J --> K["11. Armonizar el Suelo (Sección 8)"]
    K --> L["12. Exportar a TIFF 16-bit o PSD Multicapa con Máscaras"]
```

