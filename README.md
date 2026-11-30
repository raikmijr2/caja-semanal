# Caja Semanal

App web para gestionar el dinero por semanas cuando no cobras siempre lo mismo.

- Cada semana apuntas lo que has cobrado.
- Se restan los gastos fijos (los mensuales se reparten por semanas) y el ahorro.
- Lo que queda se divide entre los días que faltan hasta el próximo cobro: **"Hoy puedes gastar X €"**.
- Botón **"¿Me lo puedo permitir?"** para saber cómo te deja la semana un gasto antes de hacerlo.
- Historial semana a semana y gasto por categorías.

Todo está en un solo archivo: [`caja-semanal.html`](caja-semanal.html). Está publicado como Artifact de Claude, que guarda los datos de cada usuario en privado. Si lo abres fuera de Claude, los datos se guardan solo en el navegador (`localStorage`).
