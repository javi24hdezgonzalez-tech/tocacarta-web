# TocaCarta · web

Página estática (`index.html`: HTML, CSS y JavaScript sin dependencias ni compilación). Solo carga las tipografías de Google Fonts.

## Archivos
- `index.html`: la web completa. Archivo principal.
- `favicon.svg`: icono de la pestaña.
- `robots.txt`: permite la indexación.
- `.gitignore`: evita subir archivos del sistema.

No incluye `vercel.json`: una web estática no lo necesita y así no se toca la configuración actual de Vercel.

## Precios
Están en el objeto `PRICING` al principio del `<script>` de `index.html`:
- `tabla.pvc` y `tabla.metal`: precio total en céntimos para cada cantidad de 10 a 200 tarjetas (posición = cantidad − 10).
- `resenas.conPack` y `resenas.independiente`: tramos de TocaReseñas (euros por tarjeta).
La calculadora, la tabla de referencia y los textos con precios salen de ahí. Los costes de fabricación no están en este proyecto.

## Contacto
La web es informativa: no hay formularios ni pedidos. Los botones de consulta abren un correo a tocacarta@gmail.com con el asunto preparado, y hay un botón para copiar la dirección.
Los diseñadores de tarjeta son vistas previas: no envían ni guardan nada.
