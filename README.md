<p align="center"><img src="assets/decodie-logo.png" alt="Decodie" width="200"></p>

# Decodie Cloud — Marketing Site

Static marketing site for [Decodie Cloud](https://decodie.app) — the hosted, team-grade home for your AI-assisted coding decisions. Distinct from the open-source marketing site at [decodie.owenbush.dev](https://decodie.owenbush.dev).

## Local development

This is a single static HTML file. To preview locally:

```bash
python3 -m http.server 8080
# or
npx http-server -p 8080
```

Then open <http://localhost:8080>.

## Deployment

Deployed to GitHub Pages from `main` (root). To configure:

1. Push to `main`
2. Repo → Settings → Pages → Source: "Deploy from a branch", Branch: `main`, Folder: `/ (root)`

The site has no build step — `index.html` and `assets/` are served as-is.

## Domain

Domain TBD. Once decided, add a `CNAME` file at the repo root with the bare domain (e.g. `decodie.app`).

## What's where

- `index.html` — single-page marketing site, all sections inline (hero, stats, logos, features, testimonial, pricing, FAQ, CTA, footer)
- `assets/` — logo and icon shared with the rest of the Decodie ecosystem

## Related

- [decodie](https://github.com/owenbush/decodie) — open-source marketing site (decodie.owenbush.dev)
- [decodie-cloud](https://github.com/owenbush/decodie-cloud) — the hosted SaaS application this site markets
- [decodie-skill](https://github.com/owenbush/decodie-skill) — the Claude Code skill that produces the entries Cloud indexes
