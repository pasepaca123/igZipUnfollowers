# Análisis de Seguidores — Instagram

Herramienta estática para detectar qué cuentas seguís que no te siguen de vuelta. Todo el procesamiento ocurre en el navegador (no hay backend ni se envían datos a ningún servidor).

## Cómo obtener tus datos de Instagram

1. Abrí Instagram → **Configuración y privacidad**
2. **Tu actividad** → **Descargar tu información**
3. Elegí formato **JSON**, seleccioná solo "Seguidores y seguidos" si querés reducir el tamaño
4. Instagram te envía un email cuando el .zip está listo para descargar

## Deploy en GitHub Pages

1. Subí este repo (o esta carpeta) a GitHub
2. En el repo: **Settings → Pages → Source**, elegí la rama (`main`) y la carpeta (`/root` o `/docs`, según dónde quede `index.html`)
3. GitHub te da una URL tipo `https://tu-usuario.github.io/tu-repo/`

No requiere build ni dependencias: es un solo archivo `index.html` con CDNs (Tailwind y JSZip) cargados desde `<script>` tags.

## Privacidad

El archivo ZIP se procesa completamente en el navegador con JSZip. Ningún dato sale de tu dispositivo.
