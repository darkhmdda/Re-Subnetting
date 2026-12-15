# Instrucciones para Claude

## Flujo de trabajo
- Trabaja y haz commit directamente en la rama `main`, y sube los cambios con `git push origin main`.
- No crees ramas ni pull requests, y no pidas confirmación para publicar: subir a `main` está autorizado.
- Sí pregunta antes de algo que no se pueda deshacer (reescribir el historial, `git push --force`, borrar archivos del usuario).
- Responde y escribe los mensajes de commit en español.
- No actualices el README con cada cambio. Espera a que una tanda de cambios esté terminada y entonces actualízalo una sola vez, o cuando el usuario lo pida.

## Privacidad
- No pongas datos personales del autor en el código, el README ni la licencia. Para ejemplos usa datos inventados.

## Proyecto
- Sitio estático (HTML, CSS y JavaScript puros, sin compilación) publicado con GitHub Pages desde `main` (carpeta raíz).
- `app.js`: cálculo IPv4, comprobación de respuestas, tabla, preguntas y Modo Examen (PDF).
- `styles.css`: tema oscuro, diseño adaptable y reglas de impresión. Colores de marca: naranja `#f07828`, fondo `#17191f`.
- `docs/readme/`: imágenes del README. No uses tonos café en el README.
- Para probar en local: `python3 -m http.server 8000` y abrir `http://localhost:8000`.
