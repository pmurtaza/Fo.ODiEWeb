# Fo.ODiEWeb

Two scroll-driven pages for Fo.ODiE:

- `index.html` — Fo.ODiE Smash (the smash-burger page)
- `menu.html` — Fo.ODiE Menu (chai, Maggi, shake, chaat)

Each page is a single self-contained HTML file. Text, dishes and prices are sample content.

## Run locally

```
node serve.js
```

Then open http://127.0.0.1:8093

## Hosting

Live on Cloudflare Pages (project `fo-odie-web`): https://fo-odie-web.pages.dev/

The site is uploaded directly, not built from this repo, so redeploy after changing a page:

```
npx wrangler pages deploy <folder with index.html and menu.html> --project-name fo-odie-web --branch main
```
