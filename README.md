# gotomarketing.co.uk

The website of [Gotomarketing](https://www.gotomarketing.co.uk), the advisory practice of
Elena Korotkova: fractional go-to-market and product marketing for technical founders
building AI, DevTools and SaaS products.

[![Home page of gotomarketing.co.uk](docs/home.png)](https://www.gotomarketing.co.uk)

## Why this repo is public

Elena is a product marketer, not an engineer, and built this site with
[Claude Code](https://claude.com/claude-code), working the way a startup product team does.
The repo shows how:

- **[Decision log](docs/DECISIONS.md):** what was decided, when and why, including the plans that slipped
- **[Pull requests](https://github.com/elenagutina/gotomarketing-site/pulls?q=is%3Apr):** changes are checked on a preview before they go live
- **[Milestones](https://github.com/elenagutina/gotomarketing-site/milestones?state=closed) and [releases](https://github.com/elenagutina/gotomarketing-site/releases):** small, numbered releases
- **[CLAUDE.md](CLAUDE.md):** the instructions Claude works from

## How it's built

- [Astro](https://astro.build): fast static pages, with almost no JavaScript
- [Netlify](https://www.netlify.com): hosting, and a preview for every pull request
- Calendly for booking, loaded only when a visitor gets near the calendar
- Fonts served from the site itself, with no requests to Google

Lighthouse scores for Home at launch (mobile): 100 for performance, accessibility, best
practices and SEO.

## Run it locally

Needs Node 22.23 or newer.

```bash
npm install
npm run dev      # local preview at http://localhost:4321
npm run build    # production build into dist/
```

## Where things are

- `src/pages/`: one file per page (`index.astro` is `/`, `book.astro` is `/book`)
- `src/layouts/Base.astro`: shared header, footer and `<head>`
- `src/styles/tokens.css`: brand colours and fonts, shared with the brand guide
- `brand/`: brand guide (`guide.html`), logo files, PDF snapshots
- `netlify.toml`: build settings Netlify uses on every deploy

## Using this code

You're welcome to read it and learn from it. The copy, photo, logo and brand belong to
Gotomarketing, so please don't reuse them.
