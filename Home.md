# 📖 Manual de Usuario de AstroLoom

Bienvenido a la guía oficial de **AstroLoom**, una suite integral diseñada específicamente para la captura, apilado y revelado de astrofotografía de paisaje (Nightscapes), cielo profundo de campo amplio y eventos astronómicos.

Este manual ha sido redactado pensando en fotógrafos y aficionados: **sin fórmulas matemáticas complejas ni jerga técnica innecesaria**, explicando qué hace cada botón, para qué sirve cada control deslizante y cuál es el flujo de trabajo paso a paso más eficiente para lograr resultados espectaculares.

---

---

## 1. Filosofía y Módulos de la Aplicación

### 🚀 Arranque Rápido en Windows (`astroloom.bat`)
Para iniciar AstroLoom en Windows de la manera más cómoda y sin ventanas negras de consola en segundo plano, haz **doble clic sobre el archivo `astroloom.bat`** en la carpeta principal de la aplicación:
* El lanzador detecta automáticamente si existe un entorno virtual local (`.venv` o `venv`) y arranca la interfaz usando `pythonw.exe`.
* Si no hay entorno virtual, recurre automáticamente a la instalación de Python del sistema.
* En entornos Linux/macOS o desde la terminal, puedes iniciar la suite ejecutando `./astroloom.sh` (o directamente `python run_app.py`).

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

---
