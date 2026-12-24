# Landing de carros Renault 0 km

Página de aterrizaje para los anuncios de Facebook e Instagram. Todos los botones llevan a WhatsApp.

- Es un sitio estático: solo `index.html`, sin paso de compilación.
- Los datos de contacto están en el objeto `CONFIG` al inicio del script de `index.html` (nombre, WhatsApp con indicativo 57 y sin espacios, concesionario, ciudad y horario). Mientras `whatsapp` esté vacío, los botones no abren el chat.
- Se publica con Cloudflare Pages: cada cambio en la rama `main` actualiza el sitio.
