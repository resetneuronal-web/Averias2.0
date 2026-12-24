# Historial de averías (app para mantenimiento de un matadero de pollos)

Web app instalable (PWA), un solo `index.html` sin dependencias, pensada para móvil y para funcionar SIN cobertura. Publicada con GitHub Pages en https://resetneuronal-web.github.io/Averias2.0/

## Archivos (deben estar en la raíz con estos nombres exactos)
index.html, sw.js, manifest.webmanifest, icon-192.png, icon-512.png, apple-touch-icon.png

## Reglas del proyecto
- Idioma de la interfaz y de las respuestas: español.
- El usuario trabaja solo desde el móvil (Android y iPhone). Botones grandes, uso con guantes, modo claro/oscuro automático.
- Datos en IndexedDB (base `averias`, versión 3): almacenes `registros`, `intercambios` y `parte`.
- Compartir con compañeros: exportar/importar archivo JSON (WhatsApp). Registros con notas que se fusionan sin duplicar.
- Aspecto: gris acero y rótulos en Barlow (fuente incluida en `index.html`). El color vivo solo indica estado: rojo parada, ámbar abierta, verde resuelta. Iconos de línea (`ICO`), sin emojis.
- Pantalla `inicio`: elegir entre Averías (`home`), Mi parte diario y Resumen.
- Recambios: texto separado por comas en cada avería. Los nombres distintos de una misma pieza se juntan con `recambios-alias` (localStorage), que viaja en las exportaciones como `recambiosAlias`; no se modifican las averías.
- Fotos: la primera en `foto` (compatible con versiones ≤7) y el resto en `fotos`; en las notas, solo `fotos`. Máximo 6 en cada una.
- PRIVACIDAD: el "parte diario" (almacén `parte`) es PERSONAL. Nunca debe incluirse en las exportaciones de averías. La copia personal usa `tipo:"parte-personal"` y el importador compartido debe rechazarla.
- Cada vez que cambie `index.html`, subir la versión de caché en `sw.js` (ahora `averias-v12`) para que los móviles se actualicen.
- Máquinas: Rapid, cortador de alas enteras, de puntas, de blanquetas, IQF y 13 envasadoras Mondini. Categorías en desplegables: «Líneas y cortadoras» y «Envasadoras Mondini».

## Estado
Versión 12 (borradores automáticos en localStorage con prefijo `borrador:`, formulario corto, averías parecidas, buscador sin tildes, resumen por máquina, varias fotos, pantalla de inicio, recambios con sugerencias, qué ha pasado en la semana, menú fijo abajo, aspecto sobrio, icono gris). Funciona en Android. Pendiente: probar en iPhone (Safari, Añadir a pantalla de inicio, modo avión).

## Para probar
`python3 -m http.server 8000` y abrir http://localhost:8000 (Playwright disponible para pruebas con navegador).
