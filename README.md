# TocaCarta · web

Página estática de una sola pieza (`index.html`: HTML, CSS y JavaScript sin dependencias ni build). Solo carga las tipografías de Google Fonts.

## Archivos
- `index.html`: la web completa (HTML, CSS y JavaScript en un solo archivo). Es el archivo principal.
- `favicon.svg`: icono de la pestaña del navegador.
- `robots.txt`: permite que los buscadores indexen la web.
- `vercel.json`: configuración mínima y opcional (URLs limpias y dos cabeceras de seguridad). La web funciona igual sin él.
- `.gitignore`: evita subir archivos del sistema.

## Publicar
1. Crea un repositorio nuevo en GitHub y sube todos estos archivos a la raíz.
2. En Vercel, importa el repositorio. Framework: "Other". Build Command y Output Directory: vacíos. Root Directory: `./`.
3. No hace falta instalar nada ni ejecutar comandos.

## Dónde se cambian los precios
Todo el sistema comercial sale de un único objeto `PRICING` al principio del `<script>` de `index.html` (busca `var PRICING`).

- `gamas.pvc.packs` y `gamas.metal.packs`: precio de cada pack, en euros.
- `resenas.conPack` y `resenas.independiente`: tramos y precio unitario de TocaReseñas.
- `destacado`: pack recomendado (ahora 50).
- `version`: fecha de las condiciones (se incluye en cada pedido).

Packs, tablas, calculadoras, resumen del pedido y mensaje se generan desde ese objeto. No hay precios escritos a mano en otras partes.
Los costes de fabricación y márgenes **no** están en este proyecto ni en la web.

## Cómo funciona el contacto
La web es informativa. No hay formulario de pedido, ni casilla de condiciones, ni servidor. Los botones "Consultar pack", "Consultar por correo" y "Solicitar ampliación personalizada" llevan a la sección de contacto y preparan un correo a tocacarta@gmail.com con el asunto correspondiente. Hay un botón para copiar la dirección por si el correo no se abre.

Los diseñadores de tarjeta (carta y TocaReseñas) son vistas previas: no envían nada y el logo no se guarda.
