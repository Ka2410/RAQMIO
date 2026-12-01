<p align="center">
  <img src="docs/readme-banner.svg" width="100%" alt="Raqmio bilingual digital studio banner" />
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=18&duration=2500&pause=900&color=18D5D0&center=true&vCenter=true&width=760&lines=One+brand.+Two+languages.;A+static+site+with+a+deliberate+build+pipeline.;Arabic+RTL+%2B+English+LTR." alt="Animated Raqmio tagline" />
</p>

<p align="center">
  <a href="https://ka2410.github.io/RAQMIO/"><img src="https://img.shields.io/badge/Live%20Preview-Raqmio-18D5D0?style=for-the-badge&logo=googlechrome&logoColor=06151a" alt="Raqmio live preview" /></a>
  <a href="https://github.com/Ka2410/RAQMIO/actions"><img src="https://img.shields.io/badge/Build%20%26%20Verify-GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="Raqmio CI" /></a>
</p>

<p align="center">
  <img src="public/og-image.png" width="100%" alt="Raqmio social and website preview" />
</p>

## ✦ Overview

Raqmio is a bilingual static company website. The source is organized around a single configuration file, reusable Arabic/English copy, structured content, a rendering layer, and a generated production site.

The project does not require PHP or a database for its current static website.

## 🧭 Build Pipeline

```mermaid
flowchart LR
    A[site.config.mjs] --> D[Build scripts]
    B[src/copy.mjs] --> D
    C[src/content.mjs] --> D
    D --> E[dist/]
    E --> F[Local preview]
    E --> G[Static hosting]
```

## 🌍 Bilingual Experience

- Arabic pages use RTL direction.
- English pages use LTR direction.
- Shared page structure keeps both languages aligned.
- Content is maintained separately from rendering.
- Contact links and public settings are centralized in configuration.

## 🧰 Technology & Structure

| File | Responsibility |
|---|---|
| `site.config.mjs` | Domain, base path, contact, and site facts |
| `src/copy.mjs` | Arabic and English copy |
| `src/content.mjs` | Service and page data |
| `src/render.mjs` | HTML rendering |
| `src/styles.css` | Visual system |
| `src/site.js` | Browser interactions |
| `scripts/` | Build, local server, and verification |

The site uses Node.js scripts and no runtime framework is required for the generated pages.

## ▶️ Run Locally

Use Node.js 22.16.0 or later.

```bash
npm install
npm run dev
```

## 🏗️ Build & Verify

```bash
npm run build
npm run verify
```

The verification command builds the site and checks generated routes, internal navigation, metadata, accessible text alternatives, language alternates, and required assets.

## 🚀 Deployment

For the GitHub Pages project path:

```bash
SITE_URL=https://ka2410.github.io SITE_BASE=/RAQMIO npm run build
```

For a custom/root domain, build with the confirmed domain and no project base path:

```bash
SITE_URL=https://your-domain.example npm run build
```

Replace the example domain with the real approved domain before publishing. Upload the generated `dist/` contents according to the hosting workflow.

## 🧪 Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for the source-of-truth map, build rules, and pull-request checklist.

<p align="center"><sub>Clear structure. Two languages. One consistent experience.</sub></p>
