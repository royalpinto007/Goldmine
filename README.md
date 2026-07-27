# Goldmine

> Football content ideas people actually want to click, for World Cup season.

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
![Vite](https://img.shields.io/badge/built%20with-Vite-646CFF.svg)

Goldmine gives creators simple football content ideas, hooks, and first steps to test on reels, fan pages, newsletters, affiliate links, or small digital products. No income promises, no fake endorsements, no "just post daily" fluff. Just clear ideas you can test.

**Live:** https://goldmine.signalizeai.org

<!-- Add a screenshot or short GIF of the landing page and a sample idea card here (public/demo.png). -->

## What's inside

- **Free starter PDF:** 3 starter ideas, one first step each, a 7-day action plan.
- **$1 full pack:** 40 ideas, angles, and hooks for the season, via Lemon Squeezy checkout.
- A fast, UI-first landing site: homepage, `/free/`, and `/full-pack/`.

## Who it's for

Small creators and side-project builders who want tested angles during a high-attention window (World Cup season) without wading through generic "grow your account" advice.

## Local development

```bash
npm install
npm run dev
```

## Build and deploy

```bash
npm run build      # outputs dist/
npm run deploy     # Cloudflare Pages
```

Attach `goldmine.signalizeai.org` from Cloudflare Dashboard -> Workers & Pages -> `goldmine` -> Custom domains (the Pages CLI used here does not expose custom-domain attachment).

## Content notes

- Free CTA downloads `public/free-goldmine-starter.pdf` (source: `docs/free-goldmine-starter.html`).
- Paid CTA opens the Lemon Squeezy checkout for `Goldmine Full Pack` (source: `docs/goldmine-full-pack.html`).
- Regenerate both PDFs with `npm run pdfs`.
- Next version: personalized PDF generation through `n8n.agentpostmortem.com`.

## License

MIT
