# Contributing to Raqmio

Raqmio is a bilingual static website. Keep changes small, reviewable, and consistent across Arabic and English.

## Source of truth

- `site.config.mjs`: owner-controlled site facts and deployment configuration.
- `src/copy.mjs`: bilingual page copy.
- `src/content.mjs`: service and page content.
- `src/render.mjs`: HTML rendering.
- `src/styles.css` and `src/site.js`: source styles and browser behavior.
- `public/`: files copied into the generated site.
- `scripts/`: build, local server, and verification utilities.

Edit source files rather than hand-editing generated output. Do not commit local environment files or production credentials.

## Local workflow

Use Node.js 22.16.0 or later.

```bash
npm run dev
npm run verify
```

The verification command rebuilds the site and checks generated routes, navigation, metadata, required assets, and project-specific contracts.

For a production build, supply the confirmed canonical domain through `SITE_URL`. Set `SITE_BASE` only when deploying under a project subpath such as GitHub Pages. Do not publish a placeholder domain.

## Pull requests

1. Use a focused branch for one logical change.
2. Keep Arabic and English routes in sync.
3. Run `npm run verify` before opening a pull request.
4. Include screenshots for visual changes on desktop and mobile.
5. Explain any changes to canonical URLs, policies, or contact details.
