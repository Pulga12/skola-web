# SKOLA — Comparte para crecer

SKOLA es una plataforma de aprendizaje colaborativo para jóvenes estudiantes de Lima Metropolitana. Sus miembros enseñan las habilidades que dominan y reciben créditos de tiempo para aprender de otras personas. La experiencia incluye perfiles, intercambios, videollamada directa, chat, documentos y un modo de simulación para demostraciones.

## Archivos

- `index.html`: estructura de la aplicación y pantallas.
- `styles.css`: identidad visual responsiva, sin bibliotecas externas.
- `app.js`: navegación, datos demo, intercambios y sala en vivo.
- `README.md`: descripción y guía de publicación.

La aplicación no requiere instalación, compilación ni servidor propio. Los datos de cuentas, créditos, intercambios y reseñas demo se guardan localmente en `localStorage` del navegador. PeerJS 1.5.4 se carga desde un CDN para facilitar la señalización WebRTC. Para las conexiones entre navegadores se configura STUN/TURN público; su disponibilidad depende del proveedor y de las reglas de red. La app necesita abrirse mediante HTTPS para usar cámara, micrófono y pantalla compartida en producción. Si la red bloquea WebRTC, la sala ofrece Modo Simulación.

## Publicar con GitHub Pages desde el navegador

1. Inicia sesión en [github.com](https://github.com) y pulsa **New repository**.
2. Escribe `skola-web` como nombre, selecciona **Public** y crea el repositorio.
3. En el repositorio, elige **Add file → Upload files** (o **uploading an existing file**). Selecciona y arrastra los archivos sueltos `index.html`, `styles.css`, `app.js`, `README.md`, `logo-skola.webp`, `promo-1.jpg` y `promo-2.jpg`.
4. Pulsa **Commit changes** para guardar los archivos en la rama `main`.
5. Abre **Settings → Pages**. En **Build and deployment**, selecciona **Deploy from a branch**, rama **main** y carpeta **/(root)**; pulsa **Save**.
6. Cuando termine la publicación, abre `https://TU-USUARIO.github.io/skola-web/`. GitHub Pages sirve el sitio con HTTPS.

## Uso de la sala

Ambas personas abren el mismo enlace HTTPS, escriben el mismo Código de Sala y seleccionan **Tomar clase en vivo**. La primera abre la sala y la segunda se conecta con ese código. Si el aula restringe WebRTC o la red no permite establecer el enlace, cambia a **Modo Simulación** para presentar las funciones de sala, chat y documentos.

## Datos de demostración

Las cuentas y contraseñas se conservan solo en el navegador que las crea; no se envían a un backend. Usa **Mi cuenta → Reiniciar datos demo** para borrar los datos de SKOLA almacenados localmente en ese navegador. Los pagos son simulaciones académicas y no procesan dinero.


## Campaña e invitaciones

La sección Campaña muestra los videos de YouTube y las dos piezas gráficas locales `promo-1.jpg` y `promo-2.jpg`, guardadas en la raíz del proyecto. El usuario, nombre y enlace oficial de Instagram se editan juntos en `INSTAGRAM_CONFIG`, al inicio de `app.js`. Cada navegador crea un ID local `SKOLA-XXXX`; el enlace de invitación agrega un crédito al compartirlo y una bienvenida con crédito extra al visitante nuevo.
