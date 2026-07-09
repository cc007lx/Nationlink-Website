# Nationlink Hero

Marketing hero + financial-inclusion section for Nationlink, with a Maya-style
multi-brand navigation (Nationlink / Cashing / Sambayaran).

- `index.html` — the site. Static, no build step; all styling and scripts inline.
- `_ds/…/colors_and_type.css` — Nationlink design-system tokens (colors, type, motion).
- `assets/` — backgrounds generated with Higgsfield (`stars-bg.png`, `philippines-network.png`)
  and brand logos.
- `Nationlink Hero.dc.html` + `support.js` — original Claude Design source (not deployed).

## Run locally

No server needed — open `index.html` directly, or serve the folder with any
static file server.

## Deploy

Static deployment (Vercel: framework preset "Other", no build command, output
directory left empty). `vercel.json` adds immutable cache headers for assets;
`.vercelignore` keeps design sources out of the deployment.
