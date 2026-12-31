# Decision log

Lightweight record of why the site works the way it does. Newest at the bottom.

## 2026-10-29 — One brand, one site, segment landing page for BWB

Light theme with a calm developer look: dev touches (monospace labels, subtle grid,
changelog-style dates) are accents, not the whole surface. The BWB lifecycle offer
gets its own warmer landing page in the same design.
**Why:** DevTools/AI credibility and an approachable B2C offer without running two
brands. The AI shift becomes a copy change, not a redesign.

## 2026-10-29 — Sitemap v0

`/`, `/services`, `/lifecycle`, `/work`, `/writing`, `/about`, `/book`; later
`/library` and `/speaking`. Case studies, posts, templates and talks are each a
content type from day one.
**Why:** future sections get added as content, not as a rebuild.

## 2026-10-29 — Stack: Astro + GitHub + Netlify, Calendly embed

**Why:** a content site with no app logic; Astro gives fast static pages and
Markdown content. Netlify gives auto-deploys and branch previews (the real-world
PR workflow). Next.js is heavier than needed; Framer/Webflow would skip the
software-building experience.

## 2026-10-29 — Artefacts

Do: brief, light reference teardown, sitemap, light user flow, design system as a
living page in the site, tech decision log, light SEO/analytics plan, a11y/perf QA,
launch checklist, measurement plan.
Low-fi wireframes in Figma (for the experience; not pixel-perfect).
Positioning & Messaging, copy deck and tone of voice done in Notion using B2B SaaS
PMM frameworks.
Skip: static mood board (replaced by 2–3 coded homepage directions), hi-fi mockups.
**Why:** keep the artefacts that inform decisions; drop the ones AI makes cheaper
to do as real code.

## 2026-10-29 — DNS stays at GoDaddy; only website records change

Google Workspace email runs on this domain. Nameservers and all email records
(MX, SPF, verification TXT) stay untouched. At go-live only the apex A record and
the `www` CNAME are pointed to Netlify.
**Why:** moving DNS to Netlify is the common way people break their email.

## 2026-10-29 — Release 1 (BWB) goes live on the real domain by 2026-11-19

`/lifecycle`, a lite Home, About and Book live on gotomarketing.co.uk for the BWB
outreach.
**Why:** sending founders to a `*.netlify.app` URL undermines credibility. This
pulls the domain connection forward into week 3.

## 2026-10-29 — Brand: Gotomarketing, with the ByteForge 8-bytes mark

The brand and trading name is Gotomarketing, matching the domain and email. The
8-bytes symbol from the unlaunched ByteForge brand carries over (the original
files were removed on 28 Dec 2026 and stay in the git history). The wordmark is reset to "Gotomarketing" in Montserrat.
Starting palette: navy `#00112C` for text, purple `#7C419D` as the accent, on a
light background.
**Why:** one name across domain, email and brand. The mark means "built for
developers", not "ByteForge", so it survives the rename, and its up-right
diagonal reads as forward motion.

## 2026-10-29 — Brand guide is a living page; the PDF is a snapshot

`brand/guide.html` is the source of truth. PDFs in `brand/exports/` are dated,
versioned prints of it. v0.1 adds Inter (body) and JetBrains Mono (dev touches) as
provisional fonts, plus light-theme neutrals and lavender tints. v1.0 is due at the
end of Sprint 2. Later it becomes a live `/brand` page, and possibly a Figma
version.
**Why:** a one-off PDF goes stale; a page built on the same design tokens as the
site can't drift from it.

## 2026-10-29 — Fonts: Montserrat, Inter, JetBrains Mono (brand guide v0.2)

Montserrat for headings, Inter for body text and UI, JetBrains Mono for the dev
touches (labels, tags, dates), all from Google Fonts.
**Why:** Montserrat keeps the brand link to the mark. Inter reads better at small
sizes and matches the original ByteForge website mock-up. A monospace font
carries the developer feel without turning the site into a terminal.

## 2026-12-06 — Re-baseline: v1 = Home + /book, live on the real domain by ~2026-12-19

Release 1 (BWB, due 2026-11-18) did not ship. v1 is now scoped down to one strong
homepage (hero, who I help, 3 services, proof, short about, CTA) plus `/book`,
live on gotomarketing.co.uk. Two 1-week sprints: Sprint A (7–13 Dec) unblocks:
positioning for the core ICP only, Home copy, Netlify preview deploys. Sprint B
(14–20 Dec) ships: build, QA, DNS cutover. `/services`, `/work`, `/writing`, full
`/about` and `/lifecycle` move to the post-v1 backlog.
**Why:** the bottleneck was copy, not code. A live one-pager that wins calls
beats a full sitemap that isn't live. Positioning for the core segment first;
other segments follow once v1 is in prod.

## 2026-12-06 — AI founders join the core segment

The core audience is now technical B2B founders building AI, DevTools or SaaS
products, instead of B2B SaaS / DevTools with AI "anticipated". The positioning
sprint runs one track for this widened segment; Step 5 (best-fit customers)
decides whether AI is the segment, part of it, or a separate one.
**Why:** three of the four recent engagements are AI products, so this
describes the audience already being served. One track keeps the v1 date;
two parallel tracks would double the sprint.

## 2026-12-20 — Second re-baseline: v1 live by 2027-01-08 (Sprint C)

v1 (Home + `/book`) missed 19 Dec: only Netlify previews (#2) shipped. Positioning
stalled after 7 Dec, so Home copy never started and all of Sprint B was blocked.
Scope stays the same. Sprint C runs 21 Dec–8 Jan (28 Dec–1 Jan off). Positioning
closes Tue 22 Dec. Home copy is drafted Wed 23 Dec and approved Thu 24 Dec. While
it is in review, Claude builds the layout on a preview from the draft. On 4–7 Jan:
the final Home build, QA, a DNS snapshot plus approval, then the cutover. The site
also gets its own Calendly "Intro call" event (#11), replacing the Techstars one.
GitHub stays the source of truth for delivery.
**Why:** a harder push, chosen by Elena. Copy approval is the single gate, and
parallel build work removes the wait after it. This leaves room in January for the AI
workflow showcase, two case studies and a public repo.

## 2026-12-22 — Category: Fractional GTM and product marketing lead for technical founders

This replaces "Fractional CMO" as the site's category. AI stays a sector within the
core segment (with DevTools and SaaS), at least for now, so Home tells one story.
"AI-first" describes how Elena works, not who she serves. Step 7 of the positioning
sprint (the "why now" trend) is skipped for v1: no evidence yet.
**Why:** "AI-first tech products" would leave out the strongest proof (Qameta,
flakiness.io). "Fractional CMO" suggests running an existing team, which is the
weaker fit. The category also still holds without "fractional".

## 2026-12-22 — Launch pulled forward to 23 Dec, then small numbered releases

The Home copy was approved two days early and the page is built, so v1.0 moves
from 8 January to Wednesday 23 December. The website-only Calendly event (#11)
moves to v1.1; until then `/book` uses the existing event with its details hidden.
Releases follow semantic versioning: v1.0.0 is the launch, v1.0.1 would be a fix,
v1.1.0 (15 Jan) adds the AI workflow showcase, v1.2.0 (29 Jan) adds case studies.
Each release gets a git tag and GitHub release notes.
**Why:** the domain only shows a parking page, so there is nothing to lose by going
early. Small releases keep the site moving without another big-bang deadline.

## 2026-12-23 — Calendar on Home, and one Calendly event for everyone

The Calendly calendar now sits at the end of Home, and the buttons on Home scroll to
it. `/book` stays as a direct link for emails and messages. Both use one component,
which loads Calendly only when the visitor gets near it. There is no website-only
event: the existing one is renamed and keeps its URL.
**Why:** seeing free slots on the page removes a step before booking. One event keeps
setup simple and the links already sent out working.

## 2026-12-23 — Release plan to 29 January

v1.0.1 is the booking page, v1.0.2 (8 Jan) SEO basics and the public repo, v1.1
(15 Jan) the AI showcase and Hero cards, v1.2 (29 Jan) two case studies. Company names
on Home stay unlinked until v1.2, when they link to our own case studies. This repo
holds code, brand and decisions. DNS backups, original photos and contracts go in a
private Drive folder, and logins in a password manager.
**Why:** small releases keep the site moving, links to other sites send visitors away,
and the repo is about to become public.

## 2026-12-28 — SEO, AEO and GEO are one project

Getting found is one project: strategy and results in Notion, build work in GitHub
issues labelled `seo`, released with the normal milestones. January covers the basics,
light analytics, an AI search baseline and two case studies. We skip llms.txt, keyword
meta tags and Google Analytics for now. The site keeps a favicon but gets no separate
icon for phone home screens.
**Why:** Google treats AI search as part of SEO, and first-hand content matters more
than special files. Few people save a consultancy site to their home screen.

## 2026-12-28 — The repo goes public

The repo shows how the site is built: decisions, PRs, previews and releases. Before
that, old brand source files were removed, and a few planning notes that aren't about
the site were trimmed from this log. There is no open-source licence: the code is there
to read, while the copy, photo and brand stay Gotomarketing's.
The full git history, PRs, issues and releases stay, rather than starting from a clean copy.
**Why:** a public repo is proof of how the work gets done, not a claim about it.

## 2026-12-29 — GoatCounter for visitor numbers

GoatCounter counts visits, clicks on the booking buttons and confirmed bookings, on the
live site only. A new `/privacy` page says what is counted and how to opt out. We don't use
Google Analytics for now; running Google Ads would be a reason to look again.
**Why:** it's free for a site this size, sets no cookies and adds only a few kilobytes. It
answers the questions we have now: how many people come, from where, and do they book.

## 2026-12-31 — The AI showcase follows one complaint to a launch headline

Home gets a four-step section between Services and Experience: AI listens, Claude finds the
pattern, Elena decides, the founder launches. The workflow is real; the product, posts and
numbers are made up, and the section says so. The cards are HTML with each tool's name in
text and no official logos. The Slack card uses our own colours.
**Why:** it shows judgement as well as tools, which a story about building this website
would not. Slack's brand terms ask websites not to copy its look.

## 2026-12-31 — The Hero cards are a short version of the showcase

Three small cards beside the Hero text (Reddit, Notion, Product Hunt) show the same phrase
going from complaint to headline. They tell the same story as the AI showcase. They
don't move, and have no visible caption or link, so they support the headline instead of
competing with it. Vote counts are purple here and in the showcase, because red reads as a drop, and the numbers
are set near public figures for real launches and questions.
**Why:** the right side of the Hero looked empty, and this shows the work before anyone
scrolls. Reusing one story keeps the page about one idea, with no invented client data.

In the same change, step 3 of the showcase now lists the ideas that were turned down and why.
**Why:** anyone can set up the AI steps. Choosing what to say, and what to drop, is the work.
