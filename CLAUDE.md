# CLAUDE.md — gotomarketing.co.uk

## Project

Personal website for Elena on gotomarketing.co.uk. Primary job: position Elena as a
Fractional CMO / Product Marketing leader for technical B2B founders (AI, DevTools,
SaaS); the exact category comes out of the positioning sprint. Secondary jobs: portfolio, blog, and later a templates Library and a
Speaking section.

Read `docs/DECISIONS.md` before making product, design or architecture decisions.

## Audiences

1. Technical B2B founders and CEOs: AI, DevTools and SaaS (core). AI joined the
   core on 2026-12-06; see `docs/DECISIONS.md`.
2. Startup leadership teams and the people who hire for them: VC talent partners,
   HR / People directors (core — they buy and refer fractional execs).
3. Female B2C founders in the BWB community — Shopify + Klaviyo + Claude lifecycle
   offer, served by its own landing page (`/lifecycle`). Must not feel deep-tech.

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
- No silent scope creep. New ideas go to the ideas backlog, not into the build.
- Record meaningful decisions in `docs/DECISIONS.md` (date, decision, reason).
- Git: small meaningful commits; explain what each important commit represents.
  No destructive git operations without explanation and approval.

## Where things live

- Code, tech docs, decision log: this repo.
- Brand: `brand/guide.html` is the source of truth (design tokens live in its
  `:root`); `brand/logo/` holds the mark files; PDFs in `brand/exports/` are
  snapshots. Export with headless Chrome; check the page count and every page.
- Discovery work lives in the Notion hub "BUILD: gotomarketing.co.uk"
  (https://app.notion.com/p/408983089a9981a781b9c20f257a1e22): brief, teardowns,
  positioning, personas, messaging house, tone of voice, Copy Deck, Ideas &
  Opportunities (discovery backlog), Sprint Log.
- Repo: https://github.com/elenagutina/gotomarketing-site (private). Committed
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
