# Mengutibo Clicker

Juego web de clics creado como proyecto personal. Esta carpeta está preparada para publicarse como sitio estático en **GitHub Pages**.

## Jugar localmente

1. Descarga o clona este repositorio.
2. Abre `index.html` en un navegador moderno.

Para editarlo, abre la carpeta completa en Visual Studio Code. Mantén juntos `index.html`, `css/` y `js/`.

## Publicar con GitHub Pages

1. Crea un repositorio en GitHub.
2. Sube el contenido de esta carpeta al nivel raíz del repositorio (no subas la carpeta contenedora como una carpeta adicional).
3. En el repositorio, entra en **Settings → Pages**.
4. En **Build and deployment**, selecciona **Deploy from a branch**.
5. Elige la rama `main` y la carpeta `/ (root)`, y guarda.
6. Espera a que GitHub Pages publique el sitio. La dirección aparecerá en esa misma sección.

El archivo `index.html` está en la raíz y las referencias a CSS y JavaScript son relativas, por lo que están preparadas para GitHub Pages.

## Estructura

- `index.html` — página principal.
- `css/style.css` — estilos.
- `js/game.js` — lógica del juego.
- `original/` — copia de respaldo del HTML original v1.0.
- `LEEME.txt` — notas de la versión.

## Guardado

El juego utiliza almacenamiento local del navegador (`localStorage`). La partida guardada queda asociada al navegador y al sitio; no se sincroniza automáticamente entre dispositivos ni navegadores. Al publicar en GitHub Pages, el dominio será distinto del archivo local, por lo que la partida local anterior puede no aparecer en la web publicada.

## Dependencias externas

La página carga Tailwind CSS y fuentes de Google Fonts desde sus CDN. Para que esas partes visuales se carguen, el navegador necesita conexión a Internet.

## Estado

Versión de trabajo: **v1.1**. Revisa y prueba el juego en el navegador después de publicarlo.

## Licencia

No se ha añadido una licencia. Si quieres permitir que otras personas reutilicen o modifiquen el código, elige y añade una licencia explícitamente.
