# Caja Semanal

Web app para gestionar el dinero por semanas cuando no cobras siempre lo mismo.

- Cada semana apuntas lo que has cobrado.
- Se restan los gastos fijos (los mensuales se reparten por semanas) y el ahorro.
- Lo que queda se divide entre los días que faltan hasta el próximo cobro: **"Hoy puedes gastar X €"**.
- Botón **"¿Me lo puedo permitir?"** para saber cómo te deja la semana un gasto antes de hacerlo.
- **Metas de ahorro** (un coche, un viaje…): un porcentaje de lo que cobras va a cada meta hasta llegar al importe que pongas.
- Historial semana a semana y gasto por categorías.

## Instalarla en el móvil

Abre la web de GitHub Pages en el móvil y:

- **iPhone (Safari):** botón compartir → *Añadir a pantalla de inicio*.
- **Android (Chrome):** menú ⋮ → *Instalar aplicación* o *Añadir a pantalla de inicio*.

Funciona sin conexión una vez instalada.

## Dónde se guardan los datos

Solo en el móvil (en el almacenamiento del navegador). No se suben a ningún sitio.
En *Ajustes → Copia de seguridad* puedes guardar un archivo con tus datos y recuperarlo en otro móvil.

## Archivos

- `index.html`: toda la app.
- `manifest.webmanifest` e `icons/`: nombre e icono al instalarla.
- `sw.js`: hace que funcione sin conexión. Cambia `VERSION` cuando subas cambios para que el móvil coja la versión nueva.
