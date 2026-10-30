# gotomarketing.co.uk

Elena's Fractional CMO website. Built with [Astro](https://astro.build), hosted on Netlify.

## Run it locally

Needs Node 22.23+ (Node 26 on Elena's Mac).

```bash
npm install      # once, or after dependencies change
npm run dev      # local preview at http://localhost:4321
npm run build    # production build into dist/
```

## Where things are

- `src/pages/`: one file per page (`index.astro` is `/`, `book.astro` is `/book`)
- `src/layouts/Base.astro`: shared header, footer and `<head>`
- `src/styles/tokens.css`: brand colours and fonts, shared with the brand guide
- `brand/`: brand guide (`guide.html`), logo files, PDF snapshots
- `docs/DECISIONS.md`: why things are the way they are
- `netlify.toml`: build settings Netlify uses on every deploy
