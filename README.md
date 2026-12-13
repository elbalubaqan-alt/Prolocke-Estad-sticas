# Prolokers estadísticas

Web de estadísticas de los Prolokers, youtubers hispanos que juegan dualockes de Pokémon: combate en curso, ranking por Elo, fichas de jugadores e historial de lockes.

Es una página estática de un solo archivo (`index.html`), sin dependencias ni proceso de compilación. Las imágenes van incrustadas y solo se cargan tipografías de Google Fonts.

## Ver la web

Con GitHub Pages: **Settings → Pages → Deploy from a branch → `main` / `(root)`**.
La web quedará en `https://TU-USUARIO.github.io/NOMBRE-DEL-REPO/`.

En local basta con abrir `index.html` en el navegador.

## Editar los datos

Los datos están al principio del `<script>` de `index.html`:

- `DATA.actual`: combate en curso (jugadores, partidas y vidas).
- `DATA.jugadores`: Elo y estadísticas de cada jugador.
- `HIST`: historial de lockes, combates y equipos.
