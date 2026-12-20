# Ahorcado navideño

Sitio estático, sin backend. Publicable en GitHub Pages o Cloudflare Pages.

## Parámetros de URL
- `destinatario`: nombre que aparece en la bienvenida y el mensaje final.
- `palabra`: palabra secreta.
- `intentos`: cantidad de errores permitidos (entre 1 y 15).

Ejemplo:
`https://TU-SITIO/ahorcado/?destinatario=Martina&palabra=FELIPE&intentos=7`

La palabra se muestra en la URL y puede ser inspeccionada por quien la reciba. Para un juego casual está bien; si querés ocultarla incluso de quien inspeccione el enlace, habría que usar una función de servidor.

La música se activa con un botón porque los navegadores bloquean el autoplay. Es una melodía breve generada con tonos sintéticos, no una grabación de un villancico comercial.
