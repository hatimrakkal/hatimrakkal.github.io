# Portfolio: Hatim Rakkal

Personal portfolio built with [Quarto](https://quarto.org) and the
[Bootswatch **United**](https://bootswatch.com/united/) theme (Bootstrap 5.3).

## Project structure

```
portfolio/
├── _quarto.yml            # Quarto site configuration
├── united.css             # Bootswatch United theme (full Bootstrap 5.3.8 build)
├── styles.css             # small custom layer, strictly united-style
├── dark-mode-sync.html    # keeps data-bs-theme in sync for the light/dark toggle
├── index.qmd              # home: profile, skills, languages, contact
├── projects.qmd           # the 6 projects, with "Read more" links
├── projects/              # one detail page per project (+ explained pages)
│   ├── used-cars-kaggle.qmd
│   ├── airline-satisfaction.qmd
│   ├── airline-satisfaction-explained.qmd
│   ├── neuro-symbolic-solver.qmd          # the PFA internship
│   ├── neuro-symbolic-solver-explained.qmd
│   ├── road-traffic-anomalies.qmd
│   ├── road-traffic-anomalies-explained.qmd
│   ├── spam-classification.qmd            # multivariate statistics project
│   ├── spam-classification-explained.qmd
│   ├── sunspots-time-series.qmd
│   └── sunspots-time-series-explained.qmd
├── about.qmd              # experience (PFA internship) & education
├── assets/
│   ├── cv_hatim_rakkal.pdf
│   ├── rapport_pfa_hatim_rakkal.pdf          # 62-page PFA report
│   ├── rapport_projet_encadre_anomalies.pdf  # road-traffic project report
│   └── rapport_projet_sunspots.pdf           # sunspot project report
└── .github/workflows/publish.yml   # automatic deployment to GitHub Pages
```

## GitHub links

Five of the six projects point to their public repository
(neuro-symbolic-solver, spam-non-spam_classification,
airline-passenger-satisfaction-ml-api,
anomaly_detection_Nashville_Freeway, Sunspot-temporal-series-prediction).
The Kaggle used-car project has no
public repository yet: its card has no GitHub button; add one in
`projects.qmd` (and on its detail page) once the code is online, for example:

```html
<a href="https://github.com/hatimrakkal/repo-name" class="btn btn-primary btn-sm">GitHub</a>
```

Also remember to uncomment `site-url` in `_quarto.yml` and set it to the final
site URL (useful for SEO / link previews).

## Local development

1. Install Quarto: <https://quarto.org/docs/get-started/>
2. Start the preview:

```bash
quarto preview
```

The site is regenerated on every change; it opens at
<http://localhost:4200>.

## Deploying to GitHub Pages

### Option A: GitHub Actions (recommended)

1. Push this folder to GitHub (in a `<username>.github.io` repository for a
   root site, or in any repository for a project site).
2. In **Settings → Pages → Build and deployment**, choose
   **Source: GitHub Actions**.
3. The included `.github/workflows/publish.yml` workflow installs Quarto,
   renders the site and publishes it on every `push` to `main`.

> Project site: it will be served at `https://<username>.github.io/<repo>/`,
> remember to uncomment `site-url` with that address.

### Option B: publish the rendered site manually

```bash
quarto render
# the static site is produced in _site/
# copy the contents of _site/ wherever GitHub Pages expects it
```

`_site/` and `.quarto/` are ignored by Git (see `.gitignore`).

## Quick customization

- **Dark mode**: the light/dark toggle is enabled
  (`theme: {light: default, dark: dark}` in `_quarto.yml`, plus
  `dark-mode-sync.html` which syncs the `data-bs-theme` attribute). For a
  light-only site, simply set `theme: default` and remove
  `include-in-header`.
- **Colors**: everything comes from `united.css` (Bootswatch United,
  primary `#e95420`, Ubuntu font). `styles.css` only reuses the theme's
  color variables, so it follows whatever palette `united.css` defines.
- **Explained pages**: each project detail page except Kaggle's ends with an
  **Explain More** button leading to its `*-explained.qmd` page. All formulas
  that belong to the flow of a sentence are inline `$…$` math; standalone
  equations are centered `$$ … $$` blocks. No math symbol is ever typed as a
  bare Unicode character in prose: Greek letters, operators and comparison
  signs always go through `$…$`. All code snippets on the explained pages
  are taken verbatim from the project repositories, the uploaded notebooks
  or the project reports; nothing is invented.
- **Writing style**: no em dashes anywhere in the site copy (titles,
  descriptions, cards, prose); sentences use commas, colons or parentheses
  instead. French institutional and academic terms (CPGE, classes
  préparatoires, Baccalauréat, Projet de Fin d'Année) are kept in French.
- **Separators**: no dashed lines anywhere; contact entries use a solid
  hairline border, and no `---` horizontal rules appear in page bodies.
  Contact icons are plain glyphs (no background box).
- **Navbar / pages**: add or rename entries in `website.navbar` in
  `_quarto.yml`.
