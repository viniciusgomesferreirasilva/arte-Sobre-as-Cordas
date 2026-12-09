# Arte Sobre as Cordas

An institutional website in Brazilian Portuguese with ten static pages, HTML-rendered content, and small JavaScript interactions. Requires Node.js 20 or later; no application dependencies need to be installed.

## Run

```bash
npm run build
npm run check
npm run dev
```

Open `http://localhost:4173`. The server serves each route directly, including after a page refresh. To deploy, use `dist` as the public root and configure the host to serve each directory's `index.html`. Routes include `/`, `/a-escola`, `/cursos`, `/suporte-ao-aluno`, `/rota-musical`, `/eventos`, `/galeria`, `/aulas-online`, `/pagamentos`, and `/contato`.

Internal links use trailing slashes for generated directories. Navigation uses normal browser links and does not wait for JavaScript.

## Edit the project

- `src/content.mjs`: school details, address, social links, courses, teachers, student support options, gallery, and events.
- `src/components.mjs`: header, menu, footer, cards, address, gallery, and modal.
- `src/pages.mjs`: page composition and copy.
- `public/styles.css`: colors, fonts, layout, responsive styling, and motion.
- `public/app.js`: menus, focus behavior, modal, tabs, and contextual contact links.
- `public/assets`: WebP images from supplied materials and local fonts.

After changes, run `npm run build`. The build also generates `dist/site-config.js` with the contact values used by interactions.

## Gallery and events

Gallery items become links only when both an image and an exact, verified post URL are available. Events should be added only after their details are confirmed; draft concepts are not an announced schedule.

## SEO and publishing

Each page has a title, description, Open Graph metadata, and text-sharing metadata. The site does not infer an official domain, coordinates, or structured data. Add canonical links and a sitemap only after the official domain is confirmed.

## Automated checks

The project includes automated checks in `src/check.mjs` and browser coverage in `tests/browser.mjs`.

- `npm run check` checks site content and configuration.
- With `npm run dev` running and Playwright/Chromium available, run `node tests/browser.mjs`. The browser test checks ten routes at mobile and desktop sizes, the menu, search, filters, and contact links without sending messages.
- Run `node src/security-check.mjs` after the build.

These checks cover specific expected behavior; they do not prove that every possible issue has been tested.

## Example JavaScript logic

The search logic in `Vila-Parque` removes diacritics and lowercases text before comparing it, so searches can match labels with different capitalization or accents.

```js
function normalizeText(text) {
  return text
    .normalize('NFD')
    .replace(/[\u0300-\u036f]/g, '')
    .toLocaleLowerCase('pt-BR');
}

console.log(normalizeText('Árvore') === normalizeText('arvore')); // true
```

Use this example to practice explaining what each step does before discussing it in an interview.