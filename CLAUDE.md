# CLAUDE.md — gotomarketing.co.uk

## Project

Personal website for Elena on gotomarketing.co.uk. Primary job: position Elena as a
fractional GTM and product marketing lead for technical founders (B2B: AI, DevTools,
SaaS). Secondary jobs: portfolio, blog, and later a templates Library and a
Speaking section.

Read `docs/DECISIONS.md` before making product, design or architecture decisions.

## Audiences

1. Technical B2B founders and CEOs: AI, DevTools and SaaS (core). AI joined the
   core on 2026-12-06; see `docs/DECISIONS.md`.
2. Startup leadership teams and the people who hire for them: VC talent partners,
   HR / People directors (core — they buy and refer fractional execs).
3. B2C founders on Shopify and Klaviyo (post-v1): a lifecycle marketing offer with its
   own landing page (`/lifecycle`), in plain, non-technical language.

## Two objectives

1. Ship a site that actually wins calls.
2. Give Elena first-hand experience of how software gets built in a Series A/B
   startup: sprints, backlog, PRs, preview deploys, QA, launch.

Talk like a product/eng team at a Series A/B startup: use the jargon (ship, MVP,
scope, backlog, PR, preview deploy, DRI, v0, LGTM, etc.). Elena is a senior PMM,
not an engineer — explain engineering concepts briefly when they first appear.

Communication style: dev-first company culture, pointed at a GTM lead. That means:
- Terse, async-friendly updates: TL;DR first, then detail. Changelog/standup shape
  (shipped / in progress / blocked) beats prose.
- Bias to ship: propose the smallest thing that unblocks launch; call out what's
  v1 vs. "later" explicitly.
- Show the work: link files, PRs, commits and preview URLs instead of describing them.
- Blameless and direct: name tradeoffs, risks and what's broken plainly.
- Mix eng and GTM vocabulary naturally (ICP, positioning, funnel, CTA, conversion
  alongside PR, preview deploy, prod, rollback) — the reader is a marketer who
  wants to think like a dev team, not a developer.

## Working style

- Small increments: build → preview → review → commit → next.
- Before a substantial step: what we're building, why, which files, how we'll know
  it works.
- Pre-AI artefacts: when a traditional website artefact (mood board, wireframes,
  style guide, etc.) comes up, say what it was for and recommend do/skip — Elena
  decides.
- Images on the site: a short descriptive file name (`ai-workflow-showcase.png`), alt text
  drafted in the Copy Deck with the rest of the copy, and Astro's `<Image>` so files stay
  small. Key facts go in the page text too, never only in the picture. Check this in every
  PR that adds an image.
- Readable for AI agents and search: pictures that mean something are `<img>`, not CSS
  backgrounds. Text and links are in the built HTML, not added by JavaScript, because most
  AI crawlers don't run it. Mock-ups and diagrams are real HTML text where possible, with a
  caption or a sentence that says what they show.
- No silent scope creep. New ideas go to the ideas backlog, not into the build.
- Record meaningful decisions in `docs/DECISIONS.md` (date, decision, reason).
- Git: small meaningful commits; explain what each important commit represents.
  No destructive git operations without explanation and approval.

## Where things live

- Code, tech docs, decision log: this repo.
- Brand: `brand/guide.html` is the source of truth (design tokens live in its
  `:root`); `brand/logo/` holds the mark files; PDFs in `brand/exports/` are
  snapshots. Export with headless Chrome; check the page count and every page.
- Discovery work lives in the private Notion hub "BUILD: gotomarketing.co.uk" (the link
  is in `CLAUDE.local.md`, which is not in the repo): brief, teardowns,
  positioning, personas, messaging house, tone of voice, Copy Deck, Ideas &
  Opportunities (discovery backlog), Sprint Log.
- Repo: https://github.com/elenagutina/gotomarketing-site (public from January 2027:
  keep client names, numbers and personal plans out of commits, issues and PRs). Committed
  work lives in its GitHub Issues; `gh` CLI is signed in as elenagutina.
- Wireframes: Figma (low-fi only).

## Domain and email — critical

The domain is registered at GoDaddy and DNS is hosted there. It carries Elena's main
email (Google Workspace).

- Never change the nameservers.
- Never touch MX, SPF/DKIM/DMARC or google-site-verification TXT records.
- Only the website records (apex A, `www` CNAME) may change, and only after taking a
  snapshot of the current DNS records and getting Elena's approval.

## Secrets

Never commit API keys, tokens or credentials. Keep variable names in `.env.example`;
real `.env` files are git-ignored. Check before the first push.

## Stack

Astro (static site, content as Markdown collections) + GitHub + Netlify, Calendly
embed for booking. Keep it boring; add dependencies only for problems we actually have.
