# Test Físico Militar

App web instalable (PWA) para preparar el test físico del Ejército del Perú
según las tablas del Anexo 9 del RE 34-37.

- Puntaje por prueba y grupo de edad (varones y mujeres), con compensación por altitud.
- Plan de entrenamiento semanal con ritmos progresivos.
- Registro de marcas, peso y porcentaje de grasa.
- Funciona sin conexión y se instala en el celular ("Agregar a pantalla de inicio").

## Archivos

| Archivo | Para qué sirve |
| --- | --- |
| `index.html` | La app entera (HTML, CSS y JS en un solo archivo). |
| `manifest.webmanifest` | Datos de instalación: nombre, colores, íconos. |
| `sw.js` | Service worker: guarda la app para abrirla sin internet. |
| `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` | Íconos de la app. |

## Cómo se publica

Está servida con GitHub Pages desde la rama `main`, carpeta raíz.
No requiere compilación: basta con subir los archivos tal cual.

Los datos se guardan solamente en el navegador de cada persona
(`localStorage`); el sitio no envía nada a ningún servidor.
