# Mueble Modular

App para diseñar muebles de melamina a la medida, pensada para cualquier carpintero y para quien quiere un mueble para su casa.

- Galería de muebles para empezar, cocina por medidas, sofás y Taller para armar desde cero con piezas sueltas.
- Taller con el 3D en el centro: barra de herramientas guardada en un botón sobre el 3D (13 grupos, buscador y «?» en cada herramienta), líneas de color de los ejes al mover, indicador de ejes, deshacer, vistas y cotas.
- Fabricar: revisión antes de cortar, lista de corte en cm con tapacanto, herrajes, perforaciones, uniones y acomodo en los tableros con sobrantes.
- Cotizar: precios de referencia de Homecenter y Easy con fecha y enlace, rango de en cuánto saldría, búsqueda del precio de hoy en Homecenter, Easy y Mercado Libre, y tu propio presupuesto.
- Entregar: PDF con planos, Excel, CSV, DXF, etiquetas, mostrar al cliente con foto y video.
- Viruta, el mini carpintero: busca herramientas, hace cambios con palabras y explica cada panel con un recorrido paso a paso. Con internet usa Gemini a través del intermediario de Cloudflare (viruta.williamdavidvelezvillareal.workers.dev, que guarda la clave); sin internet sigue con su modo sencillo.
- Armado paso a paso detallado: piezas, dónde va cada tornillo con medidas, puntos y medidas en el 3D, revisión.
- Perforar y recortar: huecos redondos o rectangulares en cualquier tablero, de verdad en el 3D, con dónde va cada uno y con qué se hace en Fabricar, el PDF y el Excel. Bisagras por puerta y cierre lento.
- Viruta diseña con palabras: perfora, pone bisagras y arma en el Taller pieza por pieza; en los pedidos grandes muestra el plan con «Hazlo», pregunta con botones cuando no es claro y da ideas de un toque.
- Copiar un mueble o una cocina de una foto: la IA mira la foto y la app lo arma en 3D para editarlo (necesita internet).
- Medir con una foto: marcas 4 esquinas de la pared, de una puerta o de una hoja carta, escribes una medida y mides lo que quieras sobre la foto.

## Archivos
- `index.html`: la app.
- `three.min.js` y `jspdf.umd.min.js`: librerías del 3D y del PDF (licencia MIT, ver `LICENCIAS.txt`).
- `manifest.webmanifest` e íconos: permiten instalarla en el teléfono.
- `sw.js`: la guarda en el teléfono para que funcione sin internet.

## Publicar con GitHub Pages
1. Sube todos los archivos a la raíz de un repositorio público.
2. Settings → Pages → Build and deployment → Source: **Deploy from a branch** → Branch: **main** y **/ (root)** → Save.
3. Abre `https://TU-USUARIO.github.io/NOMBRE-DEL-REPOSITORIO/` en Chrome y usa ⋮ → **Instalar aplicación**.

## Actualizar
Sube todos los archivos del paquete nuevo encima de los anteriores (como mínimo `index.html` y `sw.js`). La app instalada toma el cambio la próxima vez que la abras con internet; si no lo ves, ciérrala del todo y ábrela otra vez.

Los proyectos se guardan en el teléfono, no en GitHub.

## Viruta con fotos (Gemini)
Para que Gemini mire fotos («Copiar de una foto», «Medir con una foto» sin medidas y la pared de la cocina), el intermediario de Cloudflare debe tener el código versión 7 (`viruta-worker.js`, va aparte, no se sube a GitHub). La clave de Gemini va solo en Cloudflare, nunca en estos archivos.

Los precios de las tiendas son de referencia (13 de noviembre de 2026): la app no puede leer precios en vivo, por eso cada uno trae su fecha y su enlace.
