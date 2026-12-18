# AGENTS.md — dixonmartinez.github.io

## 1. Project purpose

This repository contains the personal portfolio website of Dixon Martinez.

- Production URL: <https://dixonmartinez.github.io/>
- Repository: <https://github.com/dixonmartinez/dixonmartinez.github.io>
- Production branch: `master`

The site presents Dixon's professional profile, featured projects, technical skills, and links to Dixon Algo Tools, GitHub, YouTube, and MQL5.

## 2. Technology

- Astro
- Static HTML output
- CSS
- GitHub Pages
- GitHub Actions

Important files:

- `package.json` — scripts and dependencies
- `astro.config.mjs` — Astro configuration
- `src/layouts/Base.astro` — shared page layout
- `src/pages/index.astro` — Spanish home page
- `src/pages/en/index.astro` — English home page
- `src/styles/global.css` — shared visual system
- `.github/workflows/deploy.yml` — GitHub Pages deployment

## 3. Local development

Install dependencies:

    npm install

Start the local development server:

    npm run dev

Create the production build:

    npm run build

The production build must complete successfully before any delivery or commit.

## 4. Deployment

Every push to `master` triggers the GitHub Pages workflow:

    .github/workflows/deploy.yml

Do not commit generated or sensitive files.

Never commit:

- `node_modules/`
- `dist/`
- `.astro/`
- `.env`
- passwords
- authentication tokens
- API keys
- 2FA codes
- commercial MQL5 source code
- account credentials

Do not force-push to `master`.

## 5. Public routes

- Spanish home: `/`
- English home: `/en/`

Both versions must remain functional and should provide equivalent content.

## 6. Related Dixon Algo Tools project

Dixon Algo Tools is a separate project and repository.

- Repository: <https://github.com/dixonmartinez/dixon-algo-tools>
- Published site: <https://dixonmartinez.github.io/dixon-algo-tools/>
- Spanish documentation: <https://dixonmartinez.github.io/dixon-algo-tools/es/documentacion/>
- English documentation: <https://dixonmartinez.github.io/dixon-algo-tools/en/documentation/>
- Spanish support: <https://dixonmartinez.github.io/dixon-algo-tools/es/soporte/>
- English support: <https://dixonmartinez.github.io/dixon-algo-tools/en/support/>

Do not copy the Dixon Algo Tools source tree into this repository. The personal site should link to that separate project.

Internal production links should use:

- Spanish: `/dixon-algo-tools/`
- English: `/dixon-algo-tools/en/`

## 7. Official public profiles

- GitHub: <https://github.com/dixonmartinez>
- MQL5: <https://www.mql5.com/es/users/dixon.22martinez>
- YouTube: <https://www.youtube.com/@DixonAlgoTools>
- Personal website: <https://dixonmartinez.github.io/>

## 8. Published products

### New York Day Structure

- MQL5 product: <https://www.mql5.com/es/market/product/214838>
- Spanish manual: <https://dixonmartinez.github.io/dixon-algo-tools/es/documentacion/new-york-day-structure/>
- English manual: <https://dixonmartinez.github.io/dixon-algo-tools/en/documentation/new-york-day-structure/>

### Trading Session Killzones

- MQL5 product: <https://www.mql5.com/es/market/product/214853>
- Spanish manual: <https://dixonmartinez.github.io/dixon-algo-tools/es/documentacion/trading-session-killzones/>
- English manual: <https://dixonmartinez.github.io/dixon-algo-tools/en/documentation/trading-session-killzones/>

Do not invent URLs, prices, versions, publication states, or product claims.

## 9. Visual identity

The personal website uses a professional visual identity related to, but distinct from, Dixon Algo Tools.

Current design principles:

- light professional content sections
- dark navy hero and footer
- turquoise accents
- responsive cards
- clean typography
- minimal motion
- no required external fonts

Current core colors:

| Purpose | Color |
|---|---|
| Dark navy | `#0a213d` |
| Deep background | `#07182c` |
| Turquoise accent | `#18c9ba` |
| Light background | `#f5f8fa` |
| Primary text | `#0c1728` |
| Muted text | `#5d6b7b` |

Preserve adequate contrast and mobile usability.

## 10. Content rules

- Maintain Spanish and English versions with equivalent scope.
- Keep product descriptions factual.
- Do not publish trading signals.
- Do not promise profit, accuracy, or future results.
- Do not claim proven institutional participation.
- Do not expose personal security information.
- Do not publish private account or activation data.
- Do not add forms that request trading-account credentials.
- Keep the personal site a portfolio, not an independent product store.
- MQL5 remains responsible for purchases, delivery, protection, and activations.
- YouTube remains the video host.
- Dixon Algo Tools remains the documentation portal.

## 11. Code and UX rules

- Prefer static HTML and CSS.
- Avoid unnecessary client-side JavaScript.
- Avoid large dependencies unless clearly justified.
- Keep pages responsive.
- Preserve keyboard-accessible links and controls.
- Add meaningful `alt` text to images.
- External links should use `target="_blank"` and `rel="noopener"` when appropriate.
- Do not break the Spanish or English language selector.
- Do not change production URLs without explicit approval.
- Do not alter deployment architecture without explaining the reason and migration steps.

## 12. Required validation

Before delivering changes, run:

    npm run build

Confirm all of the following:

- the build completes without errors;
- `/` works;
- `/en/` works;
- the ES/EN selector works;
- navigation anchors work;
- links to `/dixon-algo-tools/` work;
- MQL5 product links are correct;
- YouTube and GitHub links are correct;
- desktop layout remains usable;
- mobile layout remains usable;
- no credentials or commercial source files were added.

Report the validation result factually. Do not claim that a test passed if it was not executed.

## 13. Git workflow

For small owner-made changes, commits may go directly to `master`.

For changes made by another contributor or agent, prefer a feature branch:

    git switch -c feature/short-description

After validation:

    git add .
    git commit -m "Concise description of the change"
    git push -u origin feature/short-description

Then open a pull request into `master`.

Recommended commit-message examples:

- `Mejora la sección de proyectos personales`
- `Agrega metadatos SEO bilingües`
- `Corrige la navegación móvil`
- `Actualiza los enlaces de productos`

Do not rewrite published history or force-push.

## 14. Expected agent delivery

When completing a task, provide:

1. a concise summary of changes;
2. the list of modified files;
3. the build or test result;
4. any known limitations or pending checks;
5. a suggested commit message.

Do not deploy, push, delete branches, change repository settings, or modify secrets unless the user explicitly requests it and the available integration supports it safely.
