# Arte Sobre as Cordas

Institutional website in Brazilian Portuguese for a music school, built as ten static pages with HTML-rendered content and small JavaScript interactions — no framework and no application dependencies to install.

## What it includes

- Ten routes: home, about the school, courses, student support, musical route, events, gallery, online lessons, payments and contact.
- Content, components and page composition separated in `src/content.mjs`, `src/components.mjs` and `src/pages.mjs`.
- Responsive styling and interactions (menus, focus behavior, modal, tabs) in `public/styles.css` and `public/app.js`.
- Per-page title, description and Open Graph metadata for search and link sharing.
- Gallery items become links only when an image and an exact, verified post URL are both available; events are published only after their details are confirmed.

## Stack

- Node.js 20 or later (build, local server and checks)
- HTML, CSS and JavaScript
- Playwright/Chromium for browser checks

## Run locally

```bash
npm run build
npm run check
npm run dev
```

Then open `http://localhost:4173`. The local server serves each route directly, including after a page refresh. To deploy, use `dist` as the public root and configure the host to serve each directory's `index.html`.

## Automated checks

- `npm run check` validates site content and configuration.
- With `npm run dev` running and Playwright/Chromium available, `node tests/browser.mjs` checks the ten routes at mobile and desktop sizes, plus menu, search, filters and contact links, without sending messages.
- `node src/security-check.mjs` runs after the build.

These checks cover specific expected behavior; they do not prove every possible issue has been tested.

## What this project demonstrates

Structured front-end work without hiding behind a framework: content modeling, component composition, SEO metadata per page, accessibility-conscious interactions and automated verification of a multi-page site.

## Status and limitations

- Canonical links and a sitemap are intentionally absent until an official domain is confirmed.
- No structured data or coordinates are inferred.
- Gallery and event content depends on verified source material.

## Next steps

- Confirm the official domain, then add canonical links and a sitemap.
- Publish a public demo and screenshots to this README.
