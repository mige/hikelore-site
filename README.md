# Hikelore website

Static pages for the Hikelore app, served by GitHub Pages from `main`:
landing page (`index.html` English, `cs/index.html` Czech), privacy policy and open data (`data/`).

- No scripts, no trackers, no cookies, no external requests. Fonts are self-hosted in `fonts/`
  (Fraunces and Inter, SIL Open Font License 1.1, licence files next to them).
- Colours and fonts are the app's Golden hour theme; the tokens are CSS variables at the top of `style.css`.
- Images in `img/` are rendered from the real app (sample data, CC0 sample photos from Wikimedia Commons /
  Unsplash: ft_cliffs, ft_gorse, ft_rock, ft_cape, ft_sunset). The app icon is our own.
- Feature blocks and FAQ entries for features that are not in the release build yet are HTML comments in both
  pages. Switch them on in both languages when the feature ships.
