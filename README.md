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
(`localStorage`). El sitio no tiene servidor propio: solo la IA y el calendario que conecte
cada persona reciben lo que esa persona les pide.

## IA y Google Calendar: cada persona usa los suyos

En la app no hay ninguna clave ni cuenta de Percy. Cada persona conecta lo suyo:

- **Mi IA** (Perfil → Mi IA): cada quien pega su propia clave de API. Se guarda solo en su
  celular (`localStorage`, aparte de sus datos) y solo se envía al proveedor que elija.
  - **Gemini (recomendado, gratis):** entrar a https://aistudio.google.com/app/apikey con su
    cuenta de Google → *Crear clave de API* → copiarla y pegarla en la app → *Guardar y probar*.
  - Claude (Anthropic) o ChatGPT (OpenAI) también sirven, pero son de pago.
  - Sin clave, los botones de IA llevan a esa pantalla, y siempre queda "Copiar para otra IA".
- **Calendario sin configurar nada:**
  - Cada sesión tiene su enlace "Añadir a Google Calendar": se guarda en la cuenta de Google
    de quien lo toca.
  - "Descargar mi plan para el calendario" baja un archivo `.ics` con todas las sesiones hasta
    el examen. Se abre con la app de calendario del celular o se importa en
    calendar.google.com → Configuración → Importar y exportar.
- **Calendario de un toque (opcional):** botón "Enviar todo el plan a mi Google Calendar" con
  inicio de sesión de Google. Se activa pegando un ID de cliente OAuth en `index.html`
  (`const GOOGLE_CLIENT_ID = "";`). El ID de cliente no es secreto. Para crearlo:
  1. https://console.cloud.google.com → crear un proyecto (por ejemplo "Test Fisico").
  2. *APIs y servicios → Biblioteca* → habilitar **Google Calendar API**.
  3. *Google Auth Platform*: en *Branding*, nombre de la app y tu correo; en *Público*, tipo
     **Externo**; en *Acceso a los datos*, agregar el permiso `.../auth/calendar.events`.
  4. *Clientes → Crear cliente → Aplicación web*. En **Orígenes de JavaScript autorizados**
     poner `https://century-percylo.github.io`. Copiar el **ID de cliente**
     (termina en `.apps.googleusercontent.com`).
  5. Mientras la app está "en prueba", solo entran los correos agregados en
     *Público → Usuarios de prueba* (hasta 100). Si se publica sin verificar, Google muestra
     "Google no verificó esta app" y cada persona entra con *Configuración avanzada → Ir a la app*.

Dentro de claude.ai (artifact), la app usa la cuenta de Claude y el conector de Google Calendar
de quien la abre.

## Cuando cambies la app

Si cambias `index.html`, sube también el número de la caché en `sw.js`
(por ejemplo `const CACHE = "tfm-v2"` → `"tfm-v3"`), para que los celulares que ya la
tienen instalada tomen la versión nueva la próxima vez que la abran con internet.
