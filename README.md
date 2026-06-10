# Unleash Architecture — Interactive Animated Diagram

An interactive, animated SVG diagram of the Unleash architecture, published as a
static page on GitHub Pages.

🔗 **Live:** https://afronski.github.io/animated-unleash-architecture/

## Contents

The deployable assets live in [`public/`](public/):

- **`index.html`** — the interactive page. It inlines the diagram and bootstraps
  with no network fetch, so it works straight from the filesystem.
- **`diagram.svg`** — the standalone, self-contained diagram. Drop it into any
  project as-is.

## Local preview

Open `public/index.html` directly in a browser — no server required.

## Deployment

Every push to the default branch triggers the
[`deploy`](.github/workflows/deploy.yml) GitHub Actions workflow, which publishes
the contents of `public/` to GitHub Pages.

> One-time setup: in **Settings → Pages**, set **Source** to **GitHub Actions**.
