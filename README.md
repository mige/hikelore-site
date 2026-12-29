# Hikelore website

Static pages for the Hikelore app, served by GitHub Pages from `main`:
landing page (`index.html` English, `cs/index.html` Czech), how-to pages (`guides/` English, `cs/navody/` Czech),
privacy policy and open data (`data/`).

- No scripts, no trackers, no cookies, no external requests. Fonts are self-hosted in `fonts/`
  (Fraunces and Inter, SIL Open Font License 1.1, licence files next to them).
- Colours and fonts are the app's Golden hour theme; the tokens are CSS variables at the top of `style.css`.
- Images in `img/` are rendered from the real app with sample data. The app icon is our own. The sample photos
  are CC0 1.0 on Wikimedia Commons (published on Unsplash before its 2017 licence change, so they are CC0,
  not under the later Unsplash License). Licence checked per photo on Commons:
  - ft_cliffs: Luca Bravo, https://commons.wikimedia.org/wiki/File:Ocean_Cliffs_(Unsplash).jpg
  - ft_gorse: Ramón Salinero, https://commons.wikimedia.org/wiki/File:Flowers_on_the_coast_(Unsplash).jpg
  - ft_rock: Valentino Funghi, https://commons.wikimedia.org/wiki/File:Rock_over_the_sea_(Unsplash).jpg
  - ft_cape: Nick Kane, https://commons.wikimedia.org/wiki/File:Cape_St._Vincent,_Sagres,_Portugal_(Unsplash).jpg
  - ft_sunset: Manuel Inglez, https://commons.wikimedia.org/wiki/File:Sand_beach_at_sunset_(Unsplash).jpg
- Feature blocks and FAQ entries for features that are not in the release build yet are HTML comments in both
  pages. Switch them on in both languages when the feature ships.
