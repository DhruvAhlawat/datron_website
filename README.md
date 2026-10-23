# Datron: developer hub (static site)

The landing page at https://datronapps.com. Each app has its own site and repository
(pocketpad, kitna, hideout and luminism under `*.datronapps.com`); this page links to them.

## Editing

Plain static HTML and CSS, no build step and no JavaScript:

- `index.html`: all copy and links. Add an app by copying an `<article class="app">` block;
  `--tint` is the app's own colour, used for the glow under its icon.
- `styles.css`: colour tokens at the top (light first, dark below), then layout.
- `assets/icons/`: app icons (512 px). Keep local copies so the hub never depends on another site being up.
- `assets/brand/`: the Datron mark. `mark.svg` (ink on transparent), `icon.svg` (blue tile),
  PNG sizes, `og-image.png` (link previews). `favicon.ico` lives at the root.

`apps/*/index.html` are redirects from old paths and do not use the stylesheet.

## Preview locally

    python -m http.server 8095

then open http://localhost:8095.

## GitHub Pages

Served from the `master` branch root with the `CNAME` file.
