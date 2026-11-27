# JMLAB · Prop Firms al día

Web estática: `index.html` (diseño) + `data.json` (todos los datos).
Para actualizar la web solo hay que cambiar `data.json`; el diseño no se toca.

## Publicarla gratis (Netlify, 5 minutos, sin programar)

1. Entra en https://app.netlify.com/drop
2. Arrastra la carpeta `site` entera a la página.
3. Netlify te da una dirección del tipo `algo.netlify.app`: la web ya es pública.
4. (Opcional) En *Domain management* añade tu dominio propio (p. ej. `jmlab.com`) y sigue los pasos de DNS.

> Importante: abre la web desde la dirección de Netlify, no haciendo doble clic en `index.html`
> en tu ordenador (el navegador bloquea la carga de `data.json` desde archivos locales).

## Actualización automática (siguiente paso)

Para que `data.json` se actualice solo cada mañana, la web tiene que vivir en un repositorio de GitHub
conectado a Netlify o Vercel. Cada vez que la revisión diaria cambie `data.json` en GitHub,
la web se vuelve a publicar sola en unos segundos.
