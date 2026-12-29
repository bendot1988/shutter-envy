# SEO Roadmap — Shutter Envy

> **Internal only.** This file lives at `docs/SEO-ROADMAP.md` in the private repo. Never put it, or any audit, report or export, in `public/`: everything there is published on the live site. It was publicly readable at `/SEO-ROADMAP.md` until 15 October 2026; that URL now returns 410.

- **Owner:** _TBD (Ben / Mark / Laura — set on first PR)_
- **Last updated:** 2026-12-29 (weekly post: dining room shutters buyers guide).
- **90-day window (Q2):** 2026-05-28 → 2026-08-26 — **closed via A12**
- **Current window (Q3 / Days 90–180):** 2026-08-27 → 2026-11-25 — see §6.4 Phase 4
- **Canonical site:** https://shutter-envy.co.uk/
- **GSC property in use:** URL-prefix `https://shutter-envy.co.uk/` (canonical HTTPS apex). Domain property declined — see F9 note. Do not reopen.

---

## 1. Mission

Grow non-brand organic visibility for Shutter Envy across Leicestershire and the East Midlands without breaking a single ranking URL. The brand already shows for ~145K impressions per 90 days; most of those are wasted at positions 10–30 with sub-1% CTR. This roadmap turns existing impressions into clicks first, then expands topical and local coverage, then invests in authority and conversion.

## 2. How to use this file

- This file is the single source of truth for SEO work between launch and Day 90.
- Every action item has a stable ID (`F#`, `C#`, `A#`). IDs survive reordering and are quoted in branch names, commit messages, PR titles, and the todo list in §9.
- Status values for each item: `pending`, `in-progress`, `done`, `dropped` (with note explaining why).
- **No-silent-drops rule:** an item is `dropped` only with a one-line note. Never delete a row.
- **Off-repo work is tracked here too** (Google Business Profile, Search Console, Bing Webmaster, link outreach, citations). The note field records where the actual change was made.
- When an item ships, update its status + done date + note in the same PR that closes it.
- The KPI Metrics log in §7 is appended to monthly. Earlier rows are never edited.

## 3. Current state snapshot

### 3.1 Stack & config (verified)

- Astro **5.18.1**, `trailingSlash: 'always'`, `build.format: 'directory'` — `astro.config.mjs:11-15`.
- Sitemap via `@astrojs/sitemap` 3.2, excludes paginated news + `/brand/` — `astro.config.mjs:25-36`. **`lastmod` not configured** (gap: `F10`).
- SEO contract emits title/description/canonical/OG/Twitter/JSON-LD — `src/components/SEO.astro:17-46`.
- Per-request graph (`LocalBusiness + WebSite + WebPage`) wired in `src/layouts/BaseLayout.astro:53-62`. `PUBLIC_NOINDEX` env switch at `:43-45`.
- Schema builders in `src/lib/schema.ts`: `localBusiness`, `webSite`, `webPage`, `faqPage`, `blogPosting`, `breadcrumbList`, `service`, `aggregateRating`, `itemList`, `howTo`, `videoObject`.
- Analytics live: GA4 `G-CDBPY9EJBB`, Meta Pixel `1214905783001306`, Dotwall Stats cookieless — `src/components/Analytics.astro`.
- Robots emitter at `src/pages/robots.txt.ts:14-27`; advertises `/sitemap-index.xml`.
- Redirects in `public/_redirects` and documented in `REDIRECTS.md`.

### 3.2 Indexable page inventory (97 ranking URLs, all routes)

- **Marketing & service (19 routes):** `/`, `/about/`, `/aluminium-plantation-shutters/`, `/awnings/`, `/blind-motorisation/`, `/blindscreen/`, `/british-made-shutters/`, `/cafe-style-shutters/`, `/contact/`, `/faux-wood-shutters/`, `/news/`, `/our-blinds/`, `/our-shutters/`, `/our-shutters/colour-swatches/`, `/portchester-aluminium-shutters-leicester/`, `/privacy/`, `/recent-work/`, `/reviews/`, `/site-map/`, `/terms/`.
- **Locations (12 + index = 13 routes):** `/locations/` and the 12 location slugs under `src/content/locations/` (slug inconsistency preserved per `CLAUDE.md` §3).
- **Blog (77 posts, root-level):** every file in `src/content/blog/` rendered by `src/pages/[slug]/index.astro`.
- **Noindexed:** `/brand/` (`src/pages/brand/index.astro:75`), `/404/`.
- Full route → source-file mapping is in Appendix B.

### 3.3 What is already strong — do not regress

- URL parity with the live WordPress site is at 104/104 (`LAUNCH.md:49`, `PARITY-REPORT.md:17`).
- Trailing-slash enforcement, www→apex 301, HTTP→HTTPS 301 all verified live (see §4 evidence).
- Per-page SEO contract is centralised — `src/components/SEO.astro` makes it impossible to render without title, description, canonical, and OG.
- Exactly one `<h1>` per page (`PARITY-REPORT.md:17, 113`).
- Brand search is healthy: 75 clicks / 334 impressions / 22.46% CTR / pos 2.57 over 90 days.

### 3.4 Known gaps with file references

- Per-location `og:image` falls back to a generic logo — `src/pages/locations/[slug]/index.astro:73` (gap: `F3`).
- `Service` schema not emitted on product pages — see `src/pages/our-shutters/index.astro:16-22`, `src/pages/our-blinds/index.astro:14-20`, `src/pages/awnings/index.astro:13-19` (gap: `F2`).
- `AggregateRating` not emitted on `/reviews/` or `/` despite visible review widget — `src/pages/reviews/index.astro:10-15` (gap: `F4`).
- Location pages render no cross-links to service pages — `src/pages/locations/[slug]/index.astro:165-169` (gap: `F7`).
- Related-posts logic is category-aware via `blog-categories.ts` — `src/layouts/ArticleLayout.astro` (`A9` done).
- Charnwood h1 typo carried from live: `Made-to-Measure Shutters in Shutters in Charnwood` — `src/content/locations/shutters-in-charnwood.md` (gap: `F5`).
- 21 dead `/locations/shutters-in-X/` links in blog bodies — listed at `PARITY-REPORT.md:71-85` (gap: `F11`).
- Dead code: `src/layouts/LocationLayout.astro` is not imported anywhere (gap: `F8`).
- Sitemap omits `lastmod` — `astro.config.mjs:25-36` (gap: `F10`).
- Bing Webmaster Tools not set up (optional — no longer tracked under F9; add separately if needed).

### 3.5 GSC baseline — 90 days ending 2026-05-26

Source: `~/Downloads/https___shutter-envy.co.uk_-Performance-on-Search-2026-05-28.xlsx` (sheets: Chart, Queries, Pages, Countries, Devices, Search appearance, Filters). Do not commit this file.

- **Clicks:** 674
- **Impressions:** 145,189
- **CTR:** 0.46%
- **Devices:** Mobile 430 / 62,805 / 0.68% / pos 16.68 · Desktop 213 / 80,560 / 0.26% / pos 22.15 · Tablet 31 / 1,824 / 1.70% / pos 11.20
- **Countries:** UK 602 / 123,313 (the only market that matters). US 16, AU 8, IE 6.
- **Brand (`shutter envy`):** 75 / 334 / 22.46% / pos 2.57.

Headline finding: the site shows for 145K impressions but desktop CTR is **0.26%**. That is the single largest lever and the entire reason Phase 1 is CTR-led rather than content-led.

## 4. Domain & GSC property

### 4.1 Verified live behaviour (2026-05-28, `curl -sIL`)

- `https://shutter-envy.co.uk/` → **200** (Netlify).
- `https://www.shutter-envy.co.uk/` → **301 → apex** → 200.
- `http://shutter-envy.co.uk/` → **301 → HTTPS apex** → 200.
- `https://shutter-envy.co.uk/our-shutters` (no slash) → **301 → `/our-shutters/`** → 200.
- `/sitemap_index.xml` (Rank Math legacy) → **301 → `/sitemap-index.xml`** → 200.
- `/window-shutters-leicestershire/` (inherited 301 from WordPress) → **301 → `/our-shutters/`** → 200.
- `/privacy-2/` (approved exception) → **301 → `/privacy/`** → 200.
- `/robots.txt` is dynamic, advertises `https://shutter-envy.co.uk/sitemap-index.xml`.

No host plumbing issues. No multi-hop chains. No fix required at this layer.

### 4.2 Property decision

- The GSC export filename `https___shutter-envy.co.uk_…` confirms a **URL-prefix property** on `https://shutter-envy.co.uk/`. Because all variants (`http://`, `www.`) 301 to the HTTPS apex, this property captures canonical traffic. Day-to-day reporting is correct.
- **Decision (2026-06-24, `F9` dropped):** keep the existing **URL-prefix** property as the sole GSC property. A separate **Domain** property (`shutter-envy.co.uk` via DNS TXT) will not be added — team preference; no DNS change required.
- **Implication:** all GSC work (sitemap submission, URL inspection, performance exports) uses `https://shutter-envy.co.uk/` as the active property. F12 is unblocked.
- **Bing Webmaster Tools:** still optional. Can be added later via GSC import or manual DNS verification; not required for Phase 1 close-out.

## 5. Strategic priorities

### 5.1 P1 — Reclaim clicks from existing rankings (CTR work)

**Why:** 145K impressions over 90 days at 0.46% CTR means the pages are seen but not chosen. The top-5 pages by impressions alone (Plantation Cost Guide, Worth-It Guide, Wood vs Faux Wood, Plantation Guide, Cafe-Style explainer) account for ~60K impressions and 200 clicks — a 1pp CTR lift on these five pages is +600 clicks/90 days. No new content. No new links. Just title-tag, description, intro, schema, and structured snippet work. This is the cheapest meaningful win on the site and it is the entire spine of Phase 1.

### 5.2 P2 — Fix local commercial intent

**Why:** Leicester is the brand's strongest local market and the closest queries to ranking. `shutters leicester` 836/pos21, `blinds leicester` 807/pos13, `shutters in leicester` 292/pos15, `made to measure blinds in leicester` 520/pos17 — combined ~2.5K impressions / 90 days hovering between pos 13 and 21. Today the Leicester location page itself ranks pos 31 with 1,189 impressions and 2 clicks. The location template provides zero topical reinforcement to service pages. Loughborough sub-queries already rank top 10 — they win automatically once the template is stronger. Derby ranks pos 57–70 with 1,316 impressions and no page — covered by Phase 2.

### 5.3 P3 — Plant pillars and close topical gaps

**Why:** Cafe-style shutters (3K+ impr / pos 18–32) now have a dedicated hub at `/cafe-style-shutters/` (`C1` shipped 2026-06-30). Faux wood has `/faux-wood-shutters/` (`C2`); arched has `/arched-window-shutters/` (`C4`); aluminium has `/aluminium-plantation-shutters/` (`C3` shipped 2026-07-28) above the product page `/portchester-aluminium-shutters-leicester/`; shutters vs blinds has `/shutters-vs-blinds-honest-uk-comparison-2026/` (`C7`); motorised bifold intent has `/motorised-blinds-for-bifold-doors-uk-buyers-guide/` (`C11` shipped 2026-08-03). Phase 2 commercial hubs and the last Phase 2 blog item are complete.

---

## 6. The 90-day roadmap

Phase boundaries are guides, not gates. An item can ship earlier if a PR opens earlier.

### 6.1 Phase 1 — Days 1–30 — Foundation and quick wins

- **F1 — Snippet polish on the top-5 impression pages.** Rewrite `title` and `description` frontmatter on `src/content/blog/how-much-do-plantation-shutters-cost-a-complete-uk-price-guide.md`, `src/content/blog/are-window-shutters-worth-it-your-complete-guide-to-cost-value-and-style.md`, `src/content/blog/the-difference-between-wooden-and-faux-wood-shutters.md`, `src/content/blog/the-complete-uk-guide-to-plantation-shutters.md`, `src/content/blog/what-are-cafe-style-shutters-and-what-is-the-point-of-them.md`. Outcome: +0.5–1pp CTR on combined ~60K impressions.
- **F2 — Add `Service` JSON-LD to product pages.** New `service()` builder in `src/lib/schema.ts`; wired into `src/pages/our-shutters/index.astro`, `our-blinds`, `awnings`, `blind-motorisation`, `blindscreen`, `british-made-shutters`, `portchester-aluminium-shutters-leicester`. Outcome: richer SERP eligibility on commercial pages.
- **F3 — Per-location `og:image` fallback.** Add a generated/manual fallback image per area; wire in `src/pages/locations/[slug]/index.astro:73` and update each `src/content/locations/*.md` frontmatter. Outcome: stronger social and link previews.
- **F4 — `AggregateRating` schema on `/reviews/` and homepage.** Use the visible Trustindex numbers as source; new builder in `src/lib/schema.ts`; wired into `src/pages/reviews/index.astro:10-15` and `src/pages/index.astro:23-37`. Outcome: stars eligibility on key SERPs.
- **F5 — Charnwood h1 fix.** Update `h1` field in `src/content/locations/shutters-in-charnwood.md` to remove the duplicated `Shutters in` segment. Outcome: clean h1 parity.
- **F6 — Per-tile click-through on `/recent-work/`.** Add per-tile target in `src/pages/recent-work/index.astro` linking each project tile to its blog post when one exists. Outcome: link equity flowing back to project posts.
- **F7 — Location → services internal links in the template.** Add a sidebar block in `src/pages/locations/[slug]/index.astro` listing `/our-shutters/`, `/our-blinds/`, `/awnings/`, `/portchester-aluminium-shutters-leicester/` with natural anchors. Outcome: topical reinforcement on 12+1 pages.
- **F8 — Remove `src/layouts/LocationLayout.astro` (dead code).** One file delete. Outcome: cleaner repo, no behavioural change.
- **F9 — GSC Domain property + Bing Webmaster Tools.** ~~Off-repo. DNS TXT verification on `shutter-envy.co.uk`.~~ **Dropped 2026-06-24** — team will use the existing URL-prefix property `https://shutter-envy.co.uk/` only. Bing remains optional.
- **F10 — Add `lastmod` to the sitemap.** Update `@astrojs/sitemap` config in `astro.config.mjs:25-36` with a `serialize` callback reading frontmatter `updatedDate ?? pubDate`. Outcome: clearer freshness signal to crawlers.
- **F11 — Sweep 21 dead `/locations/shutters-in-X/` body links in blog posts.** List of broken anchors lives at `PARITY-REPORT.md:71-85`. Either point to a real location, point to `/locations/`, or strip the link. Files: enumerated in the PARITY report. Outcome: zero internal 404s from body content.
- **F12 — Submit sitemap and request indexing on the top product pages.** Off-repo. Use the `https://shutter-envy.co.uk/` URL-prefix property in GSC. Pages: `/our-shutters/`, `/our-blinds/`, `/awnings/`, `/blind-motorisation/`, `/portchester-aluminium-shutters-leicester/`. Outcome: faster crawl pickup.

### 6.2 Phase 2 — Days 31–60 — Content and coverage

- **C1 — New commercial hub `/cafe-style-shutters/`.** New file `src/content/pages/cafe-style-shutters.md` + new route `src/pages/cafe-style-shutters/index.astro`. Wire into `Products` mega in `src/data/site.ts:79-113` and footer `src/data/site.ts:140-153`. Consolidate intent for `cafe style shutters` 1,446/pos32 + `cafe shutters` 1,245/pos31 + `cafe style window shutters` 381/pos18. Outcome: a hub that can rank where the blog can't, plus a destination for internal links from existing posts.
- **C2 — New commercial hub `/faux-wood-shutters/`.** New file `src/content/pages/faux-wood-shutters.md` + new route `src/pages/faux-wood-shutters/index.astro`. Wire into nav. Outcome: capture `faux wood shutters` 1,760/pos15 cluster; relieve the blog from carrying commercial intent.
- **C3 — New commercial hub `/aluminium-plantation-shutters/`.** New file `src/content/pages/aluminium-plantation-shutters.md` + new route. Consolidates `aluminium shutters` 471/pos19, `aluminium plantation shutters` 289/pos17, and works alongside the existing `/portchester-aluminium-shutters-leicester/` (which is product-brand specific). Outcome: a category page above the product page.
- **C4 — New commercial hub `/arched-window-shutters/`.** New file `src/content/pages/arched-window-shutters.md` + new route. Captures `arched window shutters` 558/pos13. The existing blog post `bespoke-arched-window-shutters-shutter-envy-leicestershire` keeps its URL and links into the new hub. Outcome: hub takes commercial intent, blog keeps long-tail.
- **C5 — Strengthen `/locations/shutters-in-leicester/`.** Edit `src/content/locations/shutters-in-leicester.md` to add postcode coverage (LE1–LE7 etc.), project gallery with locally-named alt text, "Where we work in Leicester" block linking to neighbouring areas, refreshed FAQs. Outcome: lift Leicester pages from pos 21–31 toward top 10.
- **C6 — Strengthen `/locations/shutters-market-harborough/`.** Edit `src/content/locations/shutters-market-harborough.md` to add a bay-window section (`market harborough bay windows` 336/pos25). Outcome: capture a bay-windows micro-intent on a location page.
- **C7 — New blog `shutters-vs-blinds-honest-2026-comparison.md`.** New file in `src/content/blog/`. Replaces or merges with the existing `/window-blinds-vs-shutters-which-is-right-for-your-home/`. If the existing slug is kept, a 301 from the old slug to the new one is logged in `REDIRECTS.md` per `CLAUDE.md` §1. Targets `shutters vs blinds` 689 + `blinds vs shutters` 302 impressions. Outcome: a single canonical comparison page.
- **C8 — Refresh `/the-complete-uk-guide-to-plantation-shutters/`.** Edit `src/content/blog/the-complete-uk-guide-to-plantation-shutters.md`: deeper TL;DR, costs sub-section, current UK price ranges, refreshed FAQs, internal links to `C1`/`C2`/`C3`/`C4`. Outcome: lift 12,196 impr / pos 22 toward pos 10.
- **C9 — Refresh `/how-much-do-plantation-shutters-cost-a-complete-uk-price-guide/`.** Edit the corresponding file in `src/content/blog/`: price table block, 2026 stamp, FAQs aligned with the cost-related queries in Appendix A. Outcome: lift 14,824 impr / pos 12 toward pos 5–8.
- **C10 — Refresh `/the-difference-between-wooden-and-faux-wood-shutters/`.** Edit the file: a clear comparison block, FAQs targeting the four faux-wood top-3 queries (any good / better than wood / how long last / expensive). Outcome: convert near-#1 rankings into clicks.
- **C11 — New blog `motorised-blinds-bifold-doors-buyers-guide-uk.md`.** New file in `src/content/blog/`. Consolidates `motorised blinds for bifold doors` 503/pos24 and city-suffix variants. Outcome: more relevant landing than the broader `/automated-blinds-for-bifold-doors-…/` post.
- **C12 — New `/locations/shutters-derby/` and `/locations/shutters-derbyshire/`.** New files in `src/content/locations/`. Approved 2026-05-28. Real local detail only — no spun content. Add to nav `Locations` mega in `src/data/site.ts:114-127`. Outcome: capture ~1,316 impr / 90 days currently leaking at pos 57–70.

### 6.3 Phase 3 — Days 61–90 — Authority, conversion, cadence

- **A1 — GBP optimisation pass.** Off-repo. Service categories, products, weekly posts, photo uploads from `/recent-work/`, Q&A seeded with the FAQs from `/our-shutters/`. Outcome: stronger local pack and brand presence.
- **A2 — Citation parity audit.** Off-repo. Yell, Bark, Houzz, Checkatrade, Trustpilot, FreeIndex, Cylex. Ensure NAP matches `src/data/site.ts:5-31` exactly. Outcome: clean local signals.
- **A3 — Acquire 3–5 contextual local backlinks.** Off-repo. Sponsorships, supplier listings, local press, county-level builder/architect directories. Outcome: domain authority lift.
- **A4 — `ItemList` carousel schema on `/news/`.** New builder in `src/lib/schema.ts`; wired in `src/pages/news/[...page].astro:70-75`. Outcome: richer news SERP eligibility.
- **A5 — `HowTo` / `VideoObject` schema where genuinely applicable.** Candidate posts only — e.g. `what-happens-during-a-shutter-installation-…`. No schema unless content matches. Outcome: rich result coverage on educational pages.
- **A6 — Inline phone-tap CTA after first H2 on blog posts.** Edit `src/layouts/ArticleLayout.astro` (likely after the article hero/intro). Mobile-only or always-visible; CTR-tested via Dotwall Stats. Outcome: shorter path to call.
- **A7 — Per-location quote-form deep-link with prefilled area.** Edit `src/pages/locations/[slug]/index.astro` enquiry block to deep-link the ClearLine widget with an `?area=` parameter (verify ClearLine supports URL params before assuming). Outcome: better attribution + UX.
- **A8 — Editorial cadence: 1 strategic blog post per fortnight.** Six topics seeded from Appendix A's longest-tail items (`shutter blinds`, `aluminium shutters in Leicestershire`, `noise-reducing shutters guide`, `bay window shutters cost 2026`, `electric blinds for bifold doors`, `cottage window shutters guide`). New files in `src/content/blog/` on cadence. Outcome: sustained topical growth into Q3.
- **A9 — Topical "see also" block on blog posts.** Replace the chronological logic in `src/layouts/ArticleLayout.astro:37-43` with a category-aware sibling-post query using `src/data/blog-categories.ts`. Outcome: stronger internal link relevance signals.
- **A10 — Lighthouse and Core Web Vitals pass on top-10 commercial pages.** Off-repo measurement; any fixes that emerge become their own IDs at Day 60–90. Outcome: ranking insurance.
- **A11 — Set up rank tracking for the top-25 opportunity queries.** Off-repo. Tool TBC (Sistrix UK, AccuRanker, or similar). Outcome: weekly visibility on the Appendix A list.
- **A12 — Q3 review.** Prefer **append Phase 4** in this file (do not delete; rename to `SEO-ROADMAP-Q2.md` only if the team wants a freeze). Outcome: continuity into Days 90–180.

### 6.4 Phase 4 — Days 90–180 — CTR on earned impressions + leftover authority

Evidence base: GSC Web export `~/Downloads/https___shutter-envy.co.uk_-Performance-on-Search-2026-09-09.xlsx` (window **2026-06-07 → 2026-09-06**; parsed 2026-09-09). Site clicks **1,898** / impr **356,288** / CTR **0.53%** vs May baseline 674 / 145,189 / 0.46%. Cost + bay guides won; commercial hubs and Leicester still waste impressions.

- **Q3-1 — Leicester location CTR pass.** `/locations/shutters-in-leicester/` showed **992 impr · 0 clicks · pos ~47** in the Sep-9 Pages sheet. Second-pass local relevance (pack signals, internal links, FAQ/snippet clarity) — **not** a URL change. Outcome: turn near-zero CTR into calls from the strongest town brand.
- **Q3-2 — Commercial hub CTR / indexing reinforcement.** `/cafe-style-shutters/`, `/faux-wood-shutters/`, `/aluminium-plantation-shutters/`, `/arched-window-shutters/` still ~pos 28–50 with early impressions. Internal links, GSC URL inspection, social/GBP — **no title/meta rewrite batch** unless a later export proves CTR collapse after pos ≤15. Outcome: hubs absorb commercial intent from blogs.
- **Q3-3 — High-impr blog snippet polish (selective).** Cost guide (520 clicks / 122K impr / pos 8.9) and other huge-impr posts still leave desktop CTR low site-wide (**0.30%**). Only rewrite titles/descriptions where CTR stays weak *after* strong position — one URL at a time. Outcome: reclaim desktop SERP waste.
- **Q3-4 — Keep room-guide + editorial cadence.** Kitchen / living / bathroom / bedroom guides had early impressions and almost no clicks in Sep-9; continue fortnightly posts + GBP/social when each ships. Outcome: topical depth without new hubs.
- **A2 — Citation parity (rolled-over).** Yell, Bark, Houzz, Checkatrade, Trustpilot, FreeIndex, Cylex — NAP vs `src/data/site.ts`. Outcome: local authority.
- **A3 — 3–5 contextual local backlinks (rolled-over).** Off-repo. Outcome: domain authority.
- **A7 — ClearLine deep-link (rolled-over, blocked).** Only if ClearLine confirms `?area=` (or equivalent) URL params. Outcome: better attribution on location CTAs.
- **A10 — Lighthouse + CWV on top-10 commercial pages (rolled-over).** Outcome: ranking insurance.
- **A11 — Rank tracking for Appendix A (rolled-over).** Tool TBC. Outcome: weekly visibility without re-opening Domain GSC.

---

## 7. KPIs and measurement

Four metrics. Add new ones cautiously.

- **K1 Primary search — Non-brand clicks per 28 days (GSC, URL-prefix property).** Brand = any query containing `shutter envy` / `shutterenvy`. Baseline below.
- **K2 Tracked positions — Number of Appendix A queries with average position ≤10 in the trailing 28 days.** Tooling: GSC API + spot check.
- **K3 Site hygiene — Build-time SEO checks (0 H1 violations, 0 missing canonicals, 0 multi-hop redirects in production).** Today: 0 / 0 / 0. Keep it there.
- **K4 Business — ClearLine form submissions per calendar month.** Source: ClearLine dashboard + sales inbox. Baseline TBC on first refresh.

### Metrics log

- **2026-09-23 (A12 Q3 close) — 92-day window 2026-06-07 → 2026-09-06.** Source: `~/Downloads/https___shutter-envy.co.uk_-Performance-on-Search-2026-09-09.xlsx` (parsed 2026-09-09; file not on disk at close-out — re-export before next K1 brand split).
  - K1: 92-day **total** clicks = **1,898** (≈2.8× May baseline 674). Brand / non-brand split **not re-run** at close-out (Queries sheet not re-accessible); trailing **28-day all-query clicks = 691** (vs baseline non-brand 28-day equiv ≈ 186).
  - K1 supporting: impressions **356,288** (≈2.5×) · CTR **0.53%** (+0.07pp) · Mobile 1,246 / Desktop 544 (**desktop CTR 0.30%**) / Tablet 108 · UK 1,713 / 312,720.
  - Headline pages: cost guide 520 clk / 122K impr / pos **8.9**; bay cost guide **163** clk / 27K / pos 9.8; aluminium guide 54 clk · MDF guide 37 clk · shutters-vs-blinds 28 clk (all ~pos 8–9).
  - Headline gaps: `/locations/shutters-in-leicester/` **992 impr / 0 clicks / pos ~47**; C1–C4 hubs early impr at pos ~28–50.
  - K2: still TBC until `A11`.
  - K3: unchanged target 0 / 0 / 0 (not re-audited this pass).
  - K4: still TBC — do not invent enquiry numbers.

- **2026-05-28 (baseline) — 90-day window 2026-02-27 → 2026-05-26.**
  - K1: 90-day total clicks = 674; brand = 75; **non-brand 90-day = 599**; **non-brand 28-day equivalent ≈ 186**.
  - K1 supporting numbers: impressions 145,189 · CTR 0.46% · avg pos site-wide ≈ 18–22.
  - K2: TBC at first reading after `A11` ships.
  - K3: 0 H1 violations · 0 missing canonicals · 0 multi-hop redirects (verified live 2026-05-28 via curl).
  - K4: TBC — request from Mark/Laura.
- **2026-11-12 (light check under Monitors):** Source: `https___shutter-envy.co.uk_-Performance-on-Search-2026-11-12.xlsx` (Web, last 28 vs previous 28; not committed). UK clicks **655** vs 580 · UK impressions **136,784** vs 113,278 · UK position **11.1** vs 10.4. Pages sum clicks **711** vs 635. **Leicester:** `/locations/shutters-in-leicester/` still **0** clicks, 249 vs 210 impressions, position **40.6** vs 47.2 — still not the winning URL; hold to **25 Nov**. **Style hubs:** café **0** vs 1 click, 535 vs 126 impressions, position **35.0** vs 33.5; faux wood **1** vs 1, 1,013 vs 804, position **26.7**; aluminium **6** vs 0 clicks, 666 vs 791, position **22.6** vs 16.2; arched **3** vs 1, 791 vs 551, position **18.5**. Query `cafe style shutters` still **0** clicks at position **10.3** (1,461 impressions) — older post still owns the SERP. **Blinds cost guide:** **31** vs 28 clicks, 12,069 vs 9,401 impressions, position **7.2** vs 6.5, CTR still ~0.26% — do not revert; Monitor to **3 Dec**. **Tracked bifold guide** still climbing: **53** vs 21 clicks. **Leads** (ClearLine sheet export 12 Nov): since 5 Nov, **6** unique form rows (all channelled Direct in the sheet); since ~15 Oct, **34** rows (26 Direct, 6 Organic Search, 1 Social, 1 Referral). Mark's three-post merge still open.

---

## 8. Conventions

- **Branch naming:** `seo/<ID>-<short-kebab>` — e.g. `seo/F1-top5-snippet-polish`, `seo/C1-cafe-style-shutters-hub`.
- **PR titles:** start with the ID in square brackets — `[F1] Snippet polish on top-5 impression pages`.
- **Commit body:** reference the ID on the first line; reference `SEO-ROADMAP.md` in the description.
- **JSON-LD validation:** every PR that touches schema must include a screenshot from the Rich Results Test or note "no schema change" in the PR body.
- **URL changes:** forbidden unless logged in `REDIRECTS.md` with a 301 in `public/_redirects` (`CLAUDE.md` §1).
- **Locale:** UK English everywhere — copy, alt text, schema strings, og:locale (`en_GB`, already set in `src/components/SEO.astro:36`).
- **Tone:** plain, homeowner-facing, never SEO-jargon. Follow the `seo-local-service-pages` skill brief.
- **No spun town-swap content.** Every location and service page has unique local detail or it doesn't ship.

## 9. Trackable todo list

Update `status` / `owner` / `done` / `note` on the same PR that closes the item. Never delete a row.

### Phase 1 — Foundation and quick wins

- [x] **F1 — Snippet polish on top-5 impression pages.** status: done · owner: Claude · done: 2026-05-28 · note: titles + descriptions rewritten on the 5 highest-impression blog posts (cost guide, worth-it guide, wood vs faux wood, complete UK guide, café-style explainer)
- [x] **F2 — Add Service JSON-LD to product pages.** status: done · owner: Claude · done: 2026-05-28 · note: new `service()` builder in `src/lib/schema.ts`; wired on /our-shutters/, /our-blinds/, /awnings/, /blind-motorisation/, /blindscreen/, /british-made-shutters/, /portchester-aluminium-shutters-leicester/
- [x] **F3 — Per-location og:image fallback.** status: done · owner: Claude · done: 2026-05-28 · note: removed generic `ogImage` from all 12 location frontmatters; route now falls back to the per-location `heroImage` already mapped in `src/pages/locations/[slug]/index.astro:39-52`
- [x] **F4 — AggregateRating schema on /reviews/ and homepage.** status: done · owner: Claude · done: 2026-05-28 · note: new `aggregateRating()` builder; emits 5.0 / 34 reviews on both pages — refresh both numbers when the highlighted-reviews list on `/reviews/` changes
- [x] **F5 — Charnwood h1 fix.** status: done · owner: Claude · done: 2026-05-28 · note: also cleaned up two H2s in the same file ("Shutter fitting in Shutters in Charnwood…", "Why homeowners in Shutters in Charnwood…")
- [x] **F6 — Per-tile click-through on /recent-work/.** status: done · owner: Claude · done: 2026-05-28 · note: extended Gallery schema with optional `href`; 12 of 13 tiles linkified to matching blog posts (one tile, "Window Shutters Leicestershire", left as lightbox-only because no unique destination existed)
- [x] **F7 — Location → services internal links in template.** status: done · owner: Claude · done: 2026-05-28 · note: new "Services in {area}" sidebar card on every location page linking to /our-shutters/, /our-blinds/, /awnings/, /blind-motorisation/, /portchester-aluminium-shutters-leicester/, /british-made-shutters/
- [x] **F8 — Delete dead src/layouts/LocationLayout.astro.** status: done · owner: Claude · done: 2026-05-28 · note: confirmed 0 imports before deleting
- [~] **F9 — Verify GSC Domain property + Bing Webmaster.** status: dropped · owner: team · done: 2026-06-24 · note: **Decision:** keep existing URL-prefix property `https://shutter-envy.co.uk/` only; Domain property via DNS TXT will not be added. Bing Webmaster Tools remains optional and is not blocking Phase 1.
- [x] **F10 — Add lastmod to sitemap.** status: done · owner: Claude · done: 2026-05-28 · note: built-time map in `astro.config.mjs` reads `updatedDate` (fallback `pubDate`, then file mtime) and passes per-URL `lastmod` to @astrojs/sitemap's `serialize` callback
- [x] **F11 — Sweep 21 dead /locations/shutters-in-X/ links in blog bodies.** status: done · owner: Claude · done: 2026-05-28 · note: 4 typos repointed to real slugs (Melton Mowbray, Birstall, Groby, Sileby); 7 references to uncovered towns unlinked; 2 absolute /shutter-installation/cafe-style-shutters/ links temporarily repointed to /our-shutters/ until C1 ships
- [x] **F12 — Submit sitemap + request indexing on top product pages.** status: done · owner: team · done: 2026-06-30 · note: `/sitemap-index.xml` submitted (Success). `/reviews/`, `/our-shutters/`, and remaining priority URLs confirmed indexed; rich-results validation passed. Phase 1 complete (F9 dropped, F12 done).

### Phase 2 — Content and coverage

- [x] **C1 — New /cafe-style-shutters/ hub.** status: done · owner: Claude · done: 2026-06-30 · note: `src/content/pages/cafe-style-shutters.md` + `src/pages/cafe-style-shutters/index.astro`; nav in Products mega + footer; 301 from `/shutter-installation/cafe-style-shutters/`; internal links from 7 posts + /our-shutters/ café-style card; hero/room/process images swapped to S-Craft manufacturer photography (removed WP AI/stock assets); pending Mark validation + GSC indexing request for `https://shutter-envy.co.uk/cafe-style-shutters/`
- [x] **C2 — New /faux-wood-shutters/ hub.** status: done · owner: Claude · done: 2026-07-16 · note: `src/content/pages/faux-wood-shutters.md` + `src/pages/faux-wood-shutters/index.astro`; Service + FAQPage JSON-LD; Products mega + footer + site map; materials CTA on /our-shutters/; internal links from faux-wood verdict, wood-vs-faux, and MDF posts. Uses existing WP install photography. Pending Mark validation + GSC indexing request for `https://shutter-envy.co.uk/faux-wood-shutters/`
- [x] **C3 — New /aluminium-plantation-shutters/ hub.** status: done · owner: Claude · done: 2026-07-28 · note: `src/content/pages/aluminium-plantation-shutters.md` + `src/pages/aluminium-plantation-shutters/index.astro`; Service + FAQPage; Products mega + footer + site map; S-Craft/Portchester photography; links from aluminium guide, Portchester page, faux-wood hub, our-shutters, locations sidebar, complete UK guide, French-door + uPVC posts. Category hub sits above product page `/portchester-aluminium-shutters-leicester/`.
- [x] **C4 — New /arched-window-shutters/ hub.** status: done · owner: Claude · done: 2026-07-22 · note: `src/content/pages/arched-window-shutters.md` + `src/pages/arched-window-shutters/index.astro`; Service + FAQPage; Products mega + footer + site map; real 2025/10 install photography; blog project links to hub
- [x] **C5 — Strengthen /locations/shutters-in-leicester/.** status: done · owner: Claude · done: 2026-07-22 · note: LE1–LE7 postcodes, project images, neighbour links, blinds section, refreshed FAQs (FAQPage), internal links to hubs
- [x] **C6 — Strengthen /locations/shutters-market-harborough/ (bay windows).** status: done · owner: Claude · done: 2026-07-22 · note: dedicated bay section, MH install photos, bay cost guide links, FAQs targeting bay intent
- [x] **C7 — New /shutters-vs-blinds-…/ blog (or merge existing).** status: done · owner: Claude · done: 2026-07-06 · note: `/shutters-vs-blinds-honest-uk-comparison-2026/` shipped — honest room-by-room comparison, 7 FAQs, cost-over-time section; targets A.11 `shutters vs blinds` cluster. **301 merge complete 2026-11-19 (Mark approved):** legacy `/window-blinds-vs-shutters-which-is-right-for-your-home/` → C7; logged in `REDIRECTS.md` + `public/_redirects`.
- [x] **C8 — Refresh /the-complete-uk-guide-to-plantation-shutters/.** status: done · owner: Claude · done: 2026-07-22 · note: TL;DR, 2026 cost table, style/material tables with hub links (C1/C2/C4 + aluminium guide), frontmatter FAQs, bumped updatedDate
- [x] **C9 — Refresh /how-much-do-plantation-shutters-cost-…/.** status: done · owner: Claude · done: 2026-06-02 · note: added "Plantation Shutters Cost — 2026 At a Glance" TL;DR block, new "Bay Window Shutter Costs" subsection (targets `bay window shutters cost 2026` query), 8 FAQs mapped to GSC cost queries (FAQPage JSON-LD now emits), "Last reviewed June 2026" body stamp, and bumped `updatedDate` so sitemap `lastmod` reflects the refresh
- [x] **C10 — Refresh /the-difference-between-wooden-and-faux-wood-shutters/.** status: done · owner: Claude · done: 2026-07-22 · note: comparison table, 2026 £ ranges, FAQs for any good / better than wood / lifespan / expensive, links to faux-wood hub
- [x] **C11 — New /motorised-blinds-for-bifold-doors-…/ blog.** status: done · owner: Claude · done: 2026-08-03 · note: `/motorised-blinds-for-bifold-doors-uk-buyers-guide/` — commercial buyer’s guide for A.21; 7 FAQs; real Loughborough motorised bifold + BlindScreen photography (no AI); links from cost guide + legacy `/automated-blinds-for-bifold-doors-stylish-smart-practical/` (kept live, points to new guide). Distinct from blackout BlindScreen post.
- [x] **C12 — New /locations/shutters-derby/ and /locations/shutters-derbyshire/.** status: done · owner: Claude · done: 2026-07-22 · note: distinct city vs county pages; nav + site map + HERO_BY_SLUG; FAQs; honest travel-from-Melton framing; no spun doorway clone

### Phase 3 — Authority, conversion, cadence

- [x] **A1 — Google Business Profile optimisation pass.** status: done · owner: team · done: 2026-08-05 · note: off-repo. NAP verified against site.ts; Products catalog added (shutters/blinds/BlindScreen/motorised/awnings) with real site photos; profile photos uploaded; motorised bifold Update scheduled Fri; categories → Primary Blinds shop + Awning supplier (removed Home Automation; Window treatment store unavailable in UI); description rewritten; public Q&A dropped by Google 2025/26 (Ask Maps) — mitigated via services/products/description + site FAQs.
- [ ] **A2 — Citation parity audit (Yell, Bark, Houzz, Checkatrade, Trustpilot).** status: doing · owner: Boby (Dotwall) · done: — · note: off-repo · rolled over twice (pending since June). **14 Dec GEO audit:** now owned by Boby and run against the AI9 source of truth. Scope: the directories this roadmap already names (Yell, Bark, Houzz, Checkatrade, Trustpilot, FreeIndex, Cylex, §6.3) plus Bing Places (AI4) and an Apple Business Connect check (AI11). Access: Dotwall creates or claims each listing; anything needing the owner's ID, insurance or payment goes to Mark as one ask (unverified which directories need it). Evidence: audit scored Shutter Envy 7/10 with A2 as the blind spot; engines place the base at Rotherby or Melton Mowbray. Decision: **Act**, review 11 Jan 2027; if not finished then, record what is blocked and why rather than rolling over a third time. Done when: each named directory is recorded as live with the AI9 details, claimed, declined or blocked, with the URL.
- [ ] **A3 — Acquire 3–5 contextual local backlinks.** status: doing · owner: Boby (Dotwall) · done: — · note: off-repo · rolled over twice (pending since June). **14 Dec GEO audit:** Boby finds and pitches the targets; types as already listed in §6.3 (sponsorships, supplier listings, local press, county-level builder or architect directories). Ask of Mark: name any local sponsorships, clubs or press contacts, and whether the manufacturers whose photography the site uses (S-Craft, Portchester, both already named in this roadmap) have a "where to buy" or installer page that could list Shutter Envy (unverified that either does). Access: none beyond Mark's yes to each outreach. Evidence: no backlink work logged since June; engines cite directories and cost guides rather than the firm's own pages. Decision: **Act**, review 11 Jan 2027; closes with the 3 to 5 target list agreed or recorded as no suitable targets (no further rollover). Done when: three real links are live, or the list is closed with reasons.
- [x] **A4 — ItemList schema on /news/.** status: done · owner: Claude · done: 2026-09-09 · note: `itemList()` builder in `src/lib/schema.ts`; wired on `/news/` with newest-first list of all blog posts (name + URL) alongside BreadcrumbList
- [x] **A5 — HowTo / VideoObject schema where genuinely applicable.** status: done · owner: Claude · done: 2026-09-16 · note: `howTo()` + `videoObject()` builders; optional blog frontmatter in `content.config.ts`; HowTo on `/what-happens-during-a-shutter-installation-a-look-behind-the-scenes/` and `/the-shutter-envy-process-from-survey-to-installation/`; VideoObject on `/automated-blinds-the-smart-way-to-add-comfort-to-your-home/` (embedded mp4). No blanket rollout.
- [x] **A6 — Inline phone-tap CTA after first H2 on blog posts.** status: done · owner: Claude · done: 2026-09-16 · note: mobile-only (`max-width: 959px`) tap bar in `ArticleLayout`; script places it after the first article `h2`; uses `business.phoneTel` / `phoneDisplay`. Desktop keeps sticky sidebar CTA.
- [ ] **A7 — Per-location quote-form deep-link.** status: pending · owner: _TBD_ · done: — · note: verify ClearLine URL-param support first · **rolled-over → Phase 4**
- [x] **A8 — Editorial cadence: 1 post per fortnight (6 topics seeded).** status: done · owner: Claude · done: 2026-06-30 · note: 6 of 6 shipped. Post 1 (2026-06-04): `/shutter-blinds-explained-uk-guide/` (A.23). Post 2 (2026-06-09): `/are-mdf-shutters-any-good-honest-uk-verdict/` (A.7). Post 3 (2026-06-09, team): `/best-blackout-blind-for-bifold-doors-leicestershire/` (A.21). Post 4 (2026-06-16): `/are-aluminium-shutters-worth-it-uk-buyers-guide/` (A.25). Post 5 (2026-06-17): `/bay-window-shutters-cost-uk-2026-guide/`. Post 6 (2026-06-30): `/do-shutters-reduce-noise-uk-honest-guide/` — honest noise-dampening guide; cottage window shutters topic withdrawn as too specialist.
- [x] **A9 — Topical "see also" block in ArticleLayout.** status: done · owner: Claude · done: 2026-09-03 · note: same-category siblings from `BLOG_CATEGORY_BY_SLUG` first (newest), fill remaining slots with newest other posts; heading becomes `More in {category label}`
- [ ] **A10 — Lighthouse + CWV pass on top-10 commercial pages.** status: pending · owner: _TBD_ · done: — · note: file follow-ups as new IDs if needed · **rolled-over → Phase 4**
- [ ] **A11 — Set up rank tracking for Appendix A queries.** status: pending · owner: _TBD_ · done: — · note: tool TBC · **rolled-over → Phase 4**
- [x] **A12 — Q3 review (append Phase 4 Days 90–180).** status: done · owner: Claude · done: 2026-09-23 · note: `https___shutter-envy.co.uk_-Performance-on-Search-2026-09-09.xlsx` — clicks 1,898 / impr 356,288 / CTR 0.53% (~2.8× / ~2.5× vs May); Leicester location 992 impr / 0 clicks. File kept live; §6.4 Phase 4 added (no rename).

### Phase 4 — Days 90–180 (opened 2026-09-23)

- [x] **Q3-1 — Leicester location CTR pass.** status: done · owner: Claude · done: 2026-10-07 (`4d7c6af`) · note: Sep-9 Pages: `/locations/shutters-in-leicester/` 992 impr / 0 clicks / pos ~47. Location title "Plantation Shutters in Leicester | Shutter Envy" → "Window Shutters in Leicester | Free Survey | Shutter Envy"; H1 → "Made-to-Measure Window Shutters in Leicester"; new meta; body adds Leicester housing types (LE2 terraces, 1930s semis, city-fringe new builds), bay/street-facing section, style links (café, full height / tier-on-tier, faux wood, aluminium, arched) and cost section (cost guide, bay cost guide, Leicester price checklist); 5 FAQs refreshed (FAQPage auto-syncs). De-cannibalised (title/meta/H1 only, **no URL change**): prices post → "Shutter Prices in Leicester 2026: Costs & Quote Checklist"; North Leics post → "North Leicestershire Shutters & Blinds | Quorn & Rothley"; Portchester → "Portchester® Aluminium Shutters – Leicester | Shutter Envy". New descriptive links into the location page from `/our-shutters/` intro ("shutters in Leicester"), Portchester specs intro ("window shutters in Leicester"), North Leics post ("shutters in Leicester"), local-business post ("window shutters in Leicester"); prices post already linked. Homepage links only via nav tile ("Leicester · Shutters in Leicester") — untouched. **Merge candidates for Mark — done 2026-11-19 (Mark approved):** `/leicester-shutters-and-blinds-transform-your-home-with-style-and-innovation/` and `/shutters-blinds-north-leicestershire/` → `/locations/shutters-in-leicester/` (local-vs-online section + north villages folded into Leicester page); legacy `/window-blinds-vs-shutters-which-is-right-for-your-home/` → C7. 301s in `REDIRECTS.md` + `public/_redirects`. Re-check Leicester impr/CTR/pos in the next GSC export (~4–6 weeks).
- [ ] **Q3-2 — Commercial hub CTR / indexing reinforcement (C1–C4).** status: pending · owner: _TBD_ · done: — · note: hubs ~pos 28–50 with early impressions; no blanket title/meta rewrite. **For the 28 Oct hub readout:** hub titles un-clipped 15 Oct (bug fix, wording unchanged) — see Q3-5. `<title>` on all four hubs changed from "…Shutter Envy…" / "…Made to Measure |…" to the full frontmatter title, so a CTR shift after 15 Oct may be partly this fix rather than hub work.
- [ ] **Q3-3 — Selective high-impr blog snippet polish.** status: in progress (one URL at a time) · owner: Claude · done: — · note: desktop CTR 0.30%; cost guide still largest impr pool
  - [x] **Q3-3a — `/how-much-do-made-to-measure-blinds-cost-uk-2026/`.** status: done · owner: Claude · done: 2026-10-08 · note: GSC baseline (3 months to 2026-10-08): **88 clicks / 22.7k impr / CTR 0.4% / pos 6.6**; searchers use generic wording ("how much do blinds cost" 556 impr / 0 clk / pos 9.3; "how much are blinds" 291 / 0 / 9.3; "blinds cost" 249 / 0 / 10.0; "…per window uk" 163 / 1 / 5.7; "…to be fitted" 120 / 0 / 6.4; "blinds price comparison" 105 / 0 / 1.1; "made to measure blinds" 108 / 0 / 15.7). Title "How Much Do Made-to-Measure Blinds Cost? UK 2026 Guide" → "How Much Do Blinds Cost? UK Prices Per Window (2026)"; description now leads with "£100–£300 per window fitted" and keeps "made-to-measure"; H1 → "How Much Do Blinds Cost in the UK? Made-to-Measure Prices Per Window". No body/price/FAQ/schema change; `updatedDate` not bumped. **Review 2026-11-05:** success = page CTR ≥ 0.7% with position within ±1 of 6.6; **revert the title** if position drops > 2 or clicks fall. Next Q3-3 candidate: plantation shutters cost guide (after hubs leave Monitor on 2026-10-28).
- [ ] **Q3-4 — Room-guide + editorial cadence continue.** status: in progress · owner: Claude · done: — · note: early room-guide impr, near-zero clicks in Sep-9
  - [x] **Q3-4a — Fortnightly post: `/shutter-louvre-sizes-uk-guide/`.** status: done · owner: Claude · done: 2026-10-12 · note: louvre size guide (47/63/76/89/114mm, tilt rod vs hidden vs split tilt, quick guide by window); 8 FAQs; real install photos (Queniborough 63mm, Langham 76mm); category `guides`.
  - [x] **Q3-4b — Recent-work install posts (Facebook backlog).** status: done · owner: Claude · done: 2026-10-12 · note: 7 case studies + Recent Work tiles, category `projects`: Lowdham (`/bay-window-shutter-installation-in-lowdham/`), Whitwick (`/bay-window-shutter-installation-in-whitwick/`), Market Harborough (`/bedroom-bay-shutter-installation-in-market-harborough/`), Radcliffe-on-Trent (`/boston-shutter-installation-in-radcliffe-on-trent/`), Barwell (`/oak-hardwood-landing-shutter-in-barwell/`), Anstey (`/shaped-bathroom-shutter-in-anstey/`), Wymondham (`/solid-panel-landing-shutter-in-wymondham/`). Specs confirmed by Laura 2026-10-13 (Anstey = Montana range). 12 Sep Syston photo added to existing `/shutter-installation-in-charnwood/` (same job).
  - [x] **Q3-4c — Fortnightly post: `/duo-roller-blinds-uk-buyers-guide/`.** status: done · owner: Claude · done: 2026-11-16 · note: day-and-night / duo roller buyers guide; continues blinds series after Venetian (9 Nov) + honeycomb (2 Nov); 7 FAQs; £180–£300 from blinds cost guide; 3 images under `public/images/blog/`; category `blinds`. Gap filled: product sold on `/our-blinds/` with no dedicated guide. Not overlapping Venetian/honeycomb/motorised-bifold.
  - [x] **Q3-4d — Fortnightly post: `/vertical-blinds-uk-buyers-guide/`.** status: done · owner: Claude · done: 2026-11-23 · note: vertical blinds buyers guide for patio doors / wide windows; Vogue headrail; £110–£180 from blinds cost guide; 7 FAQs; 3 images under `public/images/blog/`; category `blinds`. Completes dedicated guides for Venetian, honeycomb, duo and vertical. Roller still points to cost guide (commodity + covered there). `/our-blinds/` vertical card linked to this guide.
  - [x] **Q3-4i — Weekly post: `/dining-room-shutters-uk-buyers-guide/`.** status: done · owner: Claude · done: 2026-12-29 · note: dining room shutters buyers guide. Café, tier-on-tier and full-height at table height. Dry dining room vs kitchen-diner materials. Prices only the published plantation cost-guide bands; café 30–40% less; bay faux-wood splay £600–£1,100. No invented dining-room tariff. 7 FAQs; 3 images in `public/images/blog/`; category `guides`. Inbound links from the living-room guide, the café-style post and the kitchen guide. No URL/title/H1 change on existing pages.
  - [x] **Q3-4h — Weekly post: `/bay-window-blinds-uk-buyers-guide/`.** status: done · owner: Claude · done: 2026-12-21 · note: bay window blinds buyers guide. One blind per facet on a splay, box or bow. Roller, Venetian, honeycomb and duo from the existing blinds guides. Verticals kept for flat wide openings. Prices only the published per-window bands from the blinds cost guide. No invented bay-blind total. Shutter comparison uses the published bay shutter band and links the bay cost guide. 7 FAQs; 3 images in `public/images/blog/`; category `blinds`. Inbound links from the blinds cost guide and the living-room shutters guide. No URL/title/H1 change on existing pages.
  - [x] **Q3-4g — Weekly post: `/dormer-window-shutters-uk-buyers-guide/`.** status: done · owner: Claude · done: 2026-12-14 · note: dormer and loft-window buyers guide. Upright dormer vs roof light (honeycomb, not a shutter). Full height, café-style, tier-on-tier, shaped heads via Montana. Louvre 47/63/76 from the louvre guide. Prices only from the plantation cost guide (standard bands; café 30–40% less; shaped costs more, no invented dormer tariff). Links Syston and Quorn installs. 7 FAQs; 3 images in `public/images/blog/`; category `guides`. Inbound links from the cottage guide, the Syston post and the Recent Work shaped bullet. No URL/title/H1 change on existing pages.
  - [x] **Q3-4f — Weekly post: `/which-shutter-range-uk-buyers-guide/`.** status: done · owner: Claude · done: 2026-12-07 · note: buyers guide to the five current plantation ranges on `/our-shutters/` (Montana hardwood, Hollywood waterproof ABS, Boston hardwood panels on an MDF frame, Georgia MDF frame with ABS louvres, Seattle entry-level MDF). Prices only where already published: MDF £120–£280 and real wood £300–£600 from the cost guide, bathroom ABS/faux wood £280–£650 from the bathroom guide. Boston and Georgia explicitly unpriced. Did not map these names onto the older Antigua/Java list. 7 FAQs; 3 images in `public/images/blog/`; category `guides`. `/our-shutters/` materials block links here. No URL/title/H1 change on existing pages.
  - [x] **Q3-4e — Weekly post: `/roller-blinds-uk-buyers-guide/`.** status: done · owner: Claude · done: 2026-11-30 · note: plain roller blinds buyers guide (kitchens, bedrooms, offices); closes the remaining blinds-series gap flagged under Q3-4c. Fabric (dim-out / blackout / wipe-clean), cassettes, honest blackout-edge-light section, £100–£180 fitted and £300–£600 motorised from the blinds cost guide, motorisation options as listed on `/our-blinds/`; 7 FAQs; 2 images in `public/images/blog/`; category `blinds`. `/our-blinds/` roller card + list now link here (was the cost guide). Ships under the open blinds cost guide Monitor (to 3 Dec): internal links only, no title/meta change to held pages.
- [x] **Q3-5 — Stop clipping titles/descriptions with "…".** status: done · owner: Claude · done: 2026-10-15 · note: live crawl 15 Oct found 50 of 158 sitemap URLs with `<title>` ending "…" (bug live since `2cba188`, 19 Aug). `src/lib/seo.ts` now never truncates: titles/descriptions render in full and the build `console.warn`s with path + length when a title is > 60 or a description > 160. ` | Shutter Envy` still appended when it fits in 60; filler padding (" Leicestershire", " Shutters") removed; stray ".." / "…." / "!." description endings fixed. New optional frontmatter `seoTitle` (all three collections) overrides `<title>` / og:title / twitter:title only — H1, cards and BlogPosting headline unchanged. `seoTitle` added on 23 pages whose full title was > 70 chars (21 legacy blog posts, `/recent-work/`, `/our-shutters/`). Not reworded (review locks): 4 hubs (Monitor to 28 Oct), `/locations/shutters-in-leicester/` (review 4 Nov), blinds cost guide (review 5 Nov). 79 `<title>`s changed (50 un-clipped, 28 padding removed, 404); 28 titles still 61–73 chars render in full with a build warning; 35 descriptions > 160 render in full with a warning. Rendering fix only — not a CTR rewrite.

- [x] **HC1 — Homepage commercial intro (from Appendix D).** status: done · owner: Claude · done: 2026-11-12 · note: new `intro` frontmatter on `src/content/pages/home.md` + `src/components/home/HomeIntro.astro`, rendered straight after the awards band (about 135 words of plain server-rendered text laid out as a short lead plus four scannable cards (What we fit / How it works / Where we work / Prices and proof) with link chips; one H2, h3 card titles, no new H1). Covers who runs it (family-run, Melton Mowbray, Mark/survey), what is fitted (shutters by material, blinds, BlindScreen®, motorisation, awnings), how it works (free survey, 10–12 weeks, 5-year shutter warranty), where (links to Leicester, Loughborough, Melton, Market Harborough, Charnwood, Derby, `/locations/`), plus links to both cost guides, `/recent-work/` and `/reviews/`. Title, description, H1, canonical and every URL unchanged. All facts taken from existing site copy. Re-run the Mission Control helpful-content check after deploy to see whether `/` moves off "Not helpful".
- [x] **HC2 — `/our-blinds/` product paths, prices, blinds-vs-shutters.** status: done · owner: Claude · done: 2026-11-19 · note: each of the six existing type cards now shows a planning price + link (Venetian/honeycomb/duo guides, motorisation page, cost guide for roller/vertical). New pricing table (£100–£300 manual / £300–£600 motorised from the blinds cost guide) and "When blinds are the better buy" vs shutters section with links to comparison, `/our-shutters/`, BlindScreen® and bifold guide. Did **not** invent Roman / Perfect Fit / pleated — those are not on the sold range. Title, description, H1, canonical and URL unchanged. Built page ~1,340 words in `<main>` (checker had read ~83). HC3–HC5 remain proposed only.
- [x] **HC4 — `/locations/` index coverage summary.** status: done · owner: Claude · done: 2026-12-03 · note: grouped cards with a blurb per area plus a free-survey block linking the cost guides (see backlog table).
- [x] **HC5 — `/about/` named people, years, and two proof jobs.** status: done · owner: Claude · done: 2026-12-10 · note: Mark, Laura and Chris and the "over 15 years in the industry" line were already on the page, so those were left as written (not turned into a company founding year). Added two proof jobs from published posts: Loughborough tracked kitchen (9 Dec) and Houghton on the Hill bedroom (24 Oct), with the existing photos and links. Review counter set to 53 Google reviews to match the 9 Dec figure already on the rest of the site; the same counter on the homepage was updated so the two pages do not disagree. `StatsRow` now prints the real number in the HTML (the count-up still runs in the browser). Title, description, H1 and URL unchanged.
- [x] **HC6 — `/awnings/` benefit copy and a proof job.** status: done · owner: Claude · done: 2026-12-17 · note: the six benefit cards had headings and empty bodies. Each now has two or three sentences from facts already on the site (model specs, the outdoor-living post, the Mountsorrel install). Sensors are described as optional. No awning price: none is published. Added the Mountsorrel cassette with its existing photo and links to the write-up, Recent Work and reviews. Checklist intro no longer says the list is "standard", because sensors are not on every awning. Title, description, H1 and URL unchanged.
- [x] **HC3 — `/news/` and `/recent-work/` index depth.** status: done · owner: Claude · done: 2026-11-26 · note: **`/news/`** was never empty (~6,800 words of server-rendered cards), but the intro was one line with no entry points. Hero intro now names the area and article count, and a "Start Here" row (5 guide cards: complete UK shutter guide, shutter cost, blinds cost, shutters vs blinds, Leicester prices) is filtered against existing slugs so it can never link to a deleted post. **`/recent-work/`** was the genuinely thin page (~158 words, image-only tiles). `Gallery.astro` gained an opt-in `captions` prop: each tile now shows a visible title + detail (town, room, product, finish, taken from the existing alt text) and a "Read the write-up" link where the tile has an `href`; the body copy adds a "What these projects show" section linking to the matching guides and hubs (bays, shaped/arched, rooms, louvre sizes, track/bypass, awnings/blinds) plus a survey CTA. Only facts already in the captions were used. Titles, descriptions, H1s, canonicals and URLs unchanged; 1 H1 each. Built `<main>` text: `/news/` ~7,290 words, `/recent-work/` ~1,220 words. The Start Here row links to the Leicester page and blinds cost guide (both under Monitor): links only, no title/meta change.

### AI visibility follow-ups (opened 2026-12-09)

From the first Share of Model report (9 Dec 2026, 15 questions, three engines, 45 answers). Items follow the standing rules: nothing here rewrites a held title, meta or H1, and anything touching the Leicester page or the blinds cost guide stays inside their Monitors (proof, FAQs and internal links only).

- [ ] **AI1 — Give "made-to-measure blinds in Leicester" a page that says what it is**
  - status: in progress. UK query-to-page check completed 28 Dec. The homepage earned all eight previous clicks for the exact query. Try service-area copy and verified job links on `/our-blinds/` before considering a new URL.
  - owner: Claude
  - done date: —
  - note: No engine named Shutter Envy and none cited the site (D & C Blinds, Barlow Blinds and Fraser James named on all three or two of three). Yet `made to measure blinds in leicester` had 10 clicks from 344 appearances at position 12.3, and `blinds leicester` 819 appearances with none. The engines do name Shutter Envy for motorised blinds and for Melton Mowbray, so the gap is the plain "blinds in Leicester" intent. Content: blind types actually sold on `/our-blinds/` (do not invent Roman, Perfect Fit or pleated), the published £100–£300 manual and £300–£600 motorised ranges linking to the blinds cost guide, areas fitted, reviews. Also check which services the Google Business Profile lists (off-repo). Do not touch the blinds cost guide title (closing proposed 3 Dec).
- [x] **AI2 — Derby: make the case for a Melton Mowbray firm that travels in**
  - status: closed — Mark (9 Dec): not really wanting Derby work, travel time is too far now. No Derby content work. Do not remove or retitle `/locations/shutters-derby/` without asking Mark; revisit only if he changes his mind
  - owner: Claude
  - done date: —
  - note: ChatGPT named six Derby firms and not Shutter Envy; Google listed it eighth of nine under "regional mobile fitters", described as travelling in; Copilot third of seven. Derby has the most shutter-search appearances in the export (10 searches, 4,873 shown, 1 click). Add Derby postcodes covered, how the survey and fitting work from Melton Mowbray, recent Derby jobs and Derby reviews on `/locations/shutters-derby/` (C12). Hypothesis (unconfirmed): engines favour firms based in the place asked about, so be honest about travel rather than claim presence. No title change on the page.
- [x] **AI3 — Put the company's name and proof into the guides the engines already cite**
  - status: done 2026-12-09 — Mark confirmed the £ ranges still sit about right (9 Dec). Added "Who these prices come from" to the plantation cost guide, "Who wrote this guide" to shutters vs blinds, and a reviews line to how-to-choose; all three now link to each other and to `/reviews/`, and how-to-choose is linked from two guides (it was only in the blog index). No titles, meta or H1 changed. Still open: add recent Leicestershire jobs once there are job posts to link
  - owner: Claude
  - done date: —
  - note: Google and Copilot cited the plantation cost guide, shutters vs blinds comparison and how-to-choose page on five answers that did not name Shutter Envy. Copilot reused the cost guide's figures on nine price lines (MDF £120–£280, faux wood £150–£350, real wood £300–£600, aluminium £400–£800+). Add an "our fitted prices" line, who runs the business, reviews, areas and recent jobs, linking to `/reviews/`. The how-to-choose page had 3 appearances: check it is indexable and linked from the cost guide and `/our-shutters/` before editing. Do not retitle either guide; the cost guide is on the Watch list.
- [ ] **AI4 — Line up review figures and listings (on-site + off-repo)**
  - status: partial — **14 Dec GEO audit: single owner Boby (Dotwall) for the off-repo part; Decision Act, review 11 Jan 2027. Access needed from Mark (one WhatsApp): add Dotwall to the verified Bing Places listing (or say which email owns it) and either a Trustpilot business login or review-invite route, or a shutter-envy.co.uk mailbox Dotwall can receive the claim or verification codes at (Mark to set up or forward; Dotwall does not hold one, unverified). Done when: Bing Places category includes shutters (Google and Bing wording checked against AI9), service areas and description checked, Trustpilot claimed or an invite route confirmed, and the result is logged here. Review velocity is AI10.** On-site figure done 2026-12-09 (Mark: "feel free to update to the live Google figure"): visible count and home schema now 5.0 from 53 on the home page, `ReviewsRow` pages and the awards box; `/reviews/` keeps its own count of the reviews listed on that page. Correction (9 Dec, Bing screenshot): the 4.7 from 33 is **Trustpilot's** rating shown in Bing's business panel ("33 Trustpilot reviews"), not a stale Bing Places number, so it cannot be edited and only rises with more Trustpilot reviews (ask recent customers). The same panel is a verified Bing Places listing whose category reads "Shades & blinds" (no shutters) with service areas Quorn, Rothley, Cossington, Nottingham, Mountsorrel and Leicestershire and a description "near Melton Mowbray": check the category and areas with Mark / Laura (needs Bing Places access). **10 Dec: Mark said "Yes please" to Boby taking on the Bing listing category and Trustpilot, so the off-repo part is now Dotwall's (needs Bing Places access and the Trustpilot login or invite route from Mark).** Refresh the 53 when the Google count moves
  - owner: Claude
  - done date: —
  - note: Google and ChatGPT showed 5.0 from 53 reviews. The home page box says "25+" (`AwardsCTABox.astro`), the home schema says 34 (`src/pages/index.astro`, `aggregateRating`), and the `/reviews/` schema uses its own total. Copilot's aluminium card showed 4.7 from 33, which the Bing panel shows is Trustpilot (checked 9 Dec). Update the site figures only to the live Google count, checked on the day, and keep schema and visible text equal. Leaders show over 200 reviews (Fraser James 328, D & C Blinds 218, 5 Day Blinds 217, Barlow 117); among shutter specialists Hello Shutters 41, Shutter Inc 34–37, Swithland 21. Ask recent customers for Google reviews. Cannot promise it changes the answers.
- [ ] **AI5 — Strengthen the Leicester page (under Monitor)**
  - status: planned — Monitor proposed to 16 Dec (not recorded; MC sign-in blocked), so proof, FAQs and internal links only
  - owner: Claude
  - done date: —
  - note: Weakest place question: fifth of five on ChatGPT, fourth of six on Google, second of five on Copilot. The Leicester page was shown 817 times at position 44.2 with 1 click, yet ChatGPT linked it on bay windows. Add Leicester suburbs and postcodes beyond LE1–LE7, recent Leicester jobs, reviews and a plain comparison of what Shutter Envy offers, then link from the bay, café-style and blinds pages. Rivals met most: Fraser James (21 of 45 answers), Barlow (19), Shuttercraft (13), Shutter Inc / Swithland / Apollo (8 each), Hello Shutters (7).
- [ ] **AI6 — Find what slid in Search Console since 10 November**
  - status: UK weekly trend and principal page losses reviewed 28 Dec. Next, check the query mix on the bay shutter cost and tracked shutter guides.
  - owner: Boby
  - done date: —
  - note: Weighted position held 10.4–11.6 every week from 8 Sep to 3 Nov, then 12.3, 13.8, 15.8 and 16.4 for the weeks from 10, 17, 24 Nov and 1 Dec; impressions per day 4,654 to 6,338; CTR 0.50% to 0.30%. Compare pages and queries week by week from a fresh export. Consistent with the cross-client pattern logged on 8 Dec (more impressions, lower positions on unchanged pages), but that is unproven. Do not thrash titles. The plantation cost guide (58 vs 142 clicks, position 13.45 vs 10.17) is the known part of it.
- [ ] **AI7 — Keep name, address and wording consistent; say interior aluminium plantation shutters**
  - status: planned — 14 Dec GEO audit: the name, address and phone values are now held in AI9 (off-site source of truth, owner Boby); AI7 keeps the aluminium wording only. Decision: Act (wording only, no title change), review 11 Jan 2027
  - owner: Claude (wording), Boby (listings, via AI9)
  - done date: —
  - note: Engines place the base at Melton Mowbray or Rotherby (LE14 2LL): keep name, address, phone and service wording identical on site, GBP and listings. On aluminium, ChatGPT put Shutter Envy third behind two roller-shutter firms in a mostly commercial list; Google and Copilot put it first. The aluminium hub already separates interior plantation from roller shutters; copy any missing sentence into the Portchester page and GBP description, not the titles.
- [ ] **AI8 — Re-run the AI visibility study monthly**
  - status: planned — next run January 2027
  - owner: Boby
  - done date: —
  - note: Same 15 questions, three engines, same scoring; the new month goes under the same private slug with the same PIN, no code change. Baseline: 33 of 45 answers (ChatGPT 11/15, Google AI 11/15, Copilot 11/15), first in 17, site linked in 32 of the 33. Add AI-visibility columns to the weekly metrics only once there are two months to compare.

### Off-site and entity actions (GEO audit, 14 Dec 2026)

Source: GEO audit of 14 Dec 2026 (Shutter Envy 7/10, Share of Model 33/45; biggest blind spot: A2 citations and A3 backlinks rolled over twice, Bing and Trustpilot not yet done). GBP, Bing Places, directories and Trustpilot were **not checked live** in the audit. Nothing here changes a held title, meta or H1 and nothing touches the Leicester Monitor (proposed to 16 Dec) or the blinds cost guide. Client contact for every ask: Mark.

**Existing items updated in place (no duplicates):** A2 (citations, now doing, owner Boby), A3 (backlinks, now doing, owner Boby), AI4 (Bing category and Trustpilot, single owner Boby, access ask spelled out), AI7 (name, address, phone now held in AI9). A7 (ClearLine deep-link, blocked), A10 (Lighthouse) and A11 (rank tracking) are on-site or tooling items, not off-site actions, so they are deliberately unchanged here and stay `pending`/blocked with owner `_TBD_`.

- [ ] **AI9 — One source of truth for name, phone, address, hours and review figures**
  - status: planned — owner: Boby (Dotwall); ask of Mark: which phone number should be primary on Google, Bing and directories
  - owner: Boby (Dotwall)
  - done date: —
  - note: **What and where:** record one agreed set of values and use it for the site (`src/data/site.ts`), the Google Business Profile, Bing Places and every listing in A2. Proposed values, taken from `site.ts` and the 9 Dec Google figures and **not yet checked live**: Shutter Envy Ltd (trading as Shutter Envy); mobile 07729 572277 (primary on the site) and Leicester landline 0116 210 6241 (secondary); The Granary, Gaddesby Lane, Rotherby, Melton Mowbray, Leicestershire LE14 2LL, written the same way everywhere (engines currently place the base at Rotherby or at Melton Mowbray); hours Mon to Thu 08:30 to 17:00, Fri 08:30 to 16:00, weekend closed (from GBP, 15 May); Google 5.0 from 53 and Trustpilot 4.7 from 33 (both 9 Dec). **Decision needed from Mark:** which of the two numbers goes on third-party listings (one number everywhere is the aim; the other stays a secondary line). **Access:** none new for the record; listings via A2, AI4 and AI11. **Evidence:** audit and AI4 show review figures of 25+, 34 and 53 across the site, schema and Google, and two numbers and two place names for the base; the on-site counts were set to 53 on 9 Dec. **Monthly check:** first Monday of each month (next 4 Jan 2027): compare Google, Trustpilot, `/reviews/`, home schema and one engine, log the numbers in the changelog. **Decision:** Act, review 11 Jan 2027. **Done when:** Mark has chosen the primary number, the values above are confirmed against live GBP and Bing Places, and the first monthly check is logged.
- [ ] **AI10 — Review velocity: Google and Trustpilot after every fit**
  - status: planned — owner: Mark (sends the ask) with Boby (wording and counts)
  - owner: Mark (the ask), Boby (Dotwall) supports
  - done date: —
  - note: **What:** after each completed fit, the team sends the customer one message asking for an honest review on Google and, where they prefer, Trustpilot. Dotwall writes a short plain wording and sets up the Trustpilot invite route with AI4. **Google review link:** not recorded in this roadmap or `site.ts` (unverified whether one exists); Boby copies it from the GBP, or asks Mark if the profile access does not cover it, before the wording is sent. **Rules:** no discount, gift or entry for a review, no asking only happy customers, no writing reviews on a customer's behalf. **Ask of Mark:** send the message after each fit (one sentence in the existing handover). **Evidence:** Google 5.0 from 53 against Fraser James 328, D & C Blinds 218, 5 Day Blinds 217 and Barlow 117 (AI4); Trustpilot 33 reviews. No promise it changes the answers. **Decision:** Act, review 11 Jan 2027. **Done when:** the wording and links are agreed, Mark confirms the routine is running, and the January check (AI9) shows new Google and Trustpilot reviews since 14 Dec.
- [ ] **AI11 — sameAs and social profile alignment; Apple Business Connect check**
  - status: planned
  - owner: Boby (Dotwall)
  - done date: —
  - note: **What and where:** check the four profiles in `sameAs` in `src/lib/schema.ts` (Facebook page `Shutter.Envy.Ltd`, Instagram `shutter.envy`, the Google Maps listing and Trustpilot, as of 14 Dec) show the AI9 name, phone, address, hours and website; add any new profile created in A2 or AI4 once it is live; check whether Shutter Envy has an Apple Business Connect listing (unverified; standard for a local business, create or claim only with Mark's yes if it needs a verification step). **Access:** Facebook and Instagram admin sit with the team: ask Mark only if a profile needs a fix Dotwall cannot reach. **Evidence:** engines name the firm inconsistently and cite directories before the site (audit; AI7). **Decision:** Act, review 11 Jan 2027. **Done when:** every `sameAs` URL resolves to a profile with the AI9 details, and Apple Business Connect is recorded as present, created or declined.

## 10. Changelog

- **2026-12-29** — **Q3-4i done:** `/dining-room-shutters-uk-buyers-guide/` — dining room shutters buyers guide. Café, tier-on-tier and full-height at table height. Prices stay on the published plantation cost-guide bands. No URL/title/H1 change on existing pages.
- **2026-12-28: Weekly review (AI1, AI6 and Leicester Monitor).** Verified the bay window blinds guide and Mountsorrel awning fitting live. UK Web 29 Nov to 26 Dec vs 1 to 28 Nov: **416 vs 607 clicks**, **142,964 vs 145,824 impressions**, average position **17.09 vs 13.19**. The seven-day UK position moved from 12.12 in the week starting 8 Nov to 18.38 in the week starting 20 Dec. Whole-export clicks: bay shutter cost **62 vs 99**, tracked shutters **19 vs 46**, homepage **21 vs 45**, plantation cost **46 vs 63**. Blinds cost **30 vs 31**. ClearLine 1 to 28 Dec: **16** distinct website enquiries vs **22** in the prior 28 days. Five arrived in the last seven days, two labelled ChatGPT. Mark already received the bay window blinds guide and fitting-photo invitation on 21 Dec.
  - **AI1:** UK exact `made to measure blinds in leicester` homepage **0 clicks / 221 impressions** vs **8 / 161**. `/our-blinds/` **0 / 39** vs **0 / 31**. Improve Leicester service copy and proof on `/our-blinds/` first. For `shutters leicester`, the homepage drew the one current click and the Leicester location page drew zero from six impressions. Monitor close `no_change_justified` still proposed, subject to confirmation.

- **2026-12-21** — **Q3-4h done:** `/bay-window-blinds-uk-buyers-guide/` — bay window blinds buyers guide. One blind per facet. Prices stay on the published per-window bands. No URL/title/H1 change on existing pages.
- **2026-12-17** — **HC6 done:** `/awnings/` benefit cards now have supporting sentences, and the Mountsorrel install is on the page with its existing photo. No awning price added. No title/meta/H1 change.
- **2026-12-17** — **Weekly readout + Act (noise guide review date only).** No title, meta or H1 change. `/do-shutters-reduce-noise-uk-honest-guide/` marked last reviewed December 2026 (it was still June). The page gained clicks (**19** vs 10) at position **12.9** vs 11.2, so the wording stays. GSC Web, all countries, last 28 vs previous 28 (`https___shutter-envy.co.uk_-Performance-on-Search-2026-12-17.xlsx`, not committed). The file is not filtered to the UK, so the page rows are the whole export. United Kingdom row: clicks **506** vs 662; UK impressions **151,887** vs 137,129; UK position **16.0** vs 11.6. Bay window cost guide **76** vs 103 clicks, position **14.6** vs 10.3. Plantation cost guide **51** vs 110, position **14.8** vs 11.9. Blinds cost guide **27** vs 30, position **6.6** vs 7.5 (held). Tracked bifold guide **24** vs 52. Homepage **33** vs 49. Leicester location **1** vs 0 clicks, 272 impressions, position **57.6**. **Leicester Monitor was due 16 Dec.** Still not the winning URL. Proposed close: `no_change_justified` (not recorded; MC sign-in blocked). More copy on that page is not the lever. Leads (ClearLine sheet, 19 Nov to 16 Dec): **18** vs **33**. Almost all Direct (**16**), plus **1** Google and **1** ChatGPT. Same attribution slip as 10 Dec. Bing category and Trustpilot still waiting on Mark's access.
- **2026-12-14** — **GEO audit: off-site and entity actions added (roadmap only, no site change).** New block "Off-site and entity actions (GEO audit, 14 Dec 2026)" after the AI visibility follow-ups. A2 (citations) and A3 (backlinks), both rolled over twice since June, now `doing` with Boby as single owner and an 11 Jan 2027 review (no third rollover). AI4 updated: single owner Boby, access ask to Mark spelled out (Bing Places access or invite, Trustpilot login or invite route, or a shutter-envy.co.uk mailbox for verification codes). AI7 now points to AI9. New: AI9 (name, phone, address, hours and review figures source of truth, monthly check; Mark to choose the primary phone number), AI10 (post-fit Google and Trustpilot review ask, never incentivised or gated), AI11 (sameAs alignment and Apple Business Connect check). A7, A10, A11 are not off-site and are unchanged. All new or updated items are **Act**, review 11 Jan 2027. Leicester Monitor (to 16 Dec) and blinds cost guide untouched. GBP, Bing Places, directories and Trustpilot not checked live in the audit; anything unverified is flagged in the items.
- **2026-12-14** — **Q3-4g done:** `/dormer-window-shutters-uk-buyers-guide/` — dormer and loft-window buyers guide. Roof lights stay a blind job. No URL/title/H1 change on existing pages.
- **2026-12-10** — **HC5 done:** `/about/` now shows the Loughborough tracked kitchen and the Houghton bedroom, with the existing photos. Review counter is 53 Google reviews, including the homepage counter, and the stat HTML no longer starts at 0. No title/meta/H1 change.
- **2026-12-10** — **Recent Work: eight pending Facebook installs published.** New project posts and gallery tiles for Loughborough (tracked kitchen, 9 Dec), Narborough bay (7 Dec), Frisby on the Wreake (9 Nov), Coalville (3 Nov), Hugglescote (28 Oct), Houghton on the Hill (24 Oct), Asfordby Valley (22 Oct) and Quorn (27 Sep). Facts taken from the Facebook captions and the photos. Reviews, jokes and posts with no town were left as drafts. No change to existing URLs, titles or H1s.
- **2026-12-10 (later)** — **Mark Sanders agreed (WhatsApp, 11:06 reply to the weekly) that Dotwall takes on the Bing Places category and Trustpilot** (AI4 off-repo). Next: ask Mark for Bing Places access (or an invite to the listing) and the Trustpilot business login or review-invite route; then change the category from "Shades & blinds" to include shutters, check the service areas, and set up a post-fit Trustpilot ask. Not started.
- **2026-12-10** — **Weekly readout + Act (plantation cost guide).** GSC Web, last 28 vs previous 28 (`https___shutter-envy.co.uk_-Performance-on-Search-2026-12-10 (1).xlsx`, not committed; the other 12-10 file in Downloads is a malformed export). All countries clicks **618** vs 708; UK clicks **574** vs 655; UK impressions **150,509** vs 136,784; UK position **15.0** vs 11.1. Brand clicks **26** vs 27. **Plantation cost guide** **56** vs 127 clicks, 27,246 vs 35,861 impressions, position **14.4** vs 10.8 (second weekly decline; page untouched between 2 Jun and 9 Dec, so SERP movement is the likely cause). `plantation shutters` **13** vs 3 clicks, 4,577 vs 7,003 impressions, position **18.6** vs 11.7. Bay window cost guide **80** vs 112 (position 13.3 vs 10.1). Blinds cost guide **33** vs 31 at position 7.0 (Monitor proposed closed 3 Dec; held). Shutters vs blinds **39** vs 23. Tracked bifold guide **34** vs 53. Homepage **43** vs 48. **Act:** plantation cost guide marked `Last reviewed: December 2026` (Mark confirmed on 9 Dec the ranges still sit about right), plus internal links to the bay window cost guide, blinds cost guide and wooden vs faux wood comparison. No title, meta or H1 change. Leicester page is under its proposed Monitor to 16 Dec: untouched. **Leads** (ClearLine sheet, live export 10 Dec), 12 Nov to 10 Dec: **24** unique (22 Direct, 2 ChatGPT; no repeats) vs **31** in the previous 28 days after removing 2 repeats and 1 test (22 Direct, 5 Google, 2 ChatGPT, 1 Facebook, 1 Other search, 1 Bing). Newest: 10 Dec Joanne Bone (LE11), 9 Dec Laura Nicholson (LE19, two bays) and Kristie Paynter (LE16, six windows, ChatGPT, landed on the Market Harborough page). The sheet shows **0 Google-attributed** rows in 28 days against 5 before, while Search Console clicks fell only modestly, so attribution is probably dropping into Direct rather than Google traffic vanishing.
- **2026-12-09** — **Mark Sanders replied to the AI visibility report; AI2 closed, AI3 and on-site AI4 shipped.** (1) Derby: not really, travel time is a little far now — AI2 closed, no Derby work. (2) Cost guide ranges (MDF £120–£280, faux wood £150–£350, real wood £300–£600, aluminium £400–£800+) still about right. (3) Update the site to the live Google figure. Site changes: review count 25/25+ and home schema 34 set to **53** (Google 5.0 from 53 as shown by Google and ChatGPT on 9 Dec) in `ReviewsRow`, `AwardsCTABox`, `home.md`, home schema and the six service/location templates; three guides gain who-we-are, review and internal-link blocks (plantation cost guide, shutters vs blinds, how to choose a specialist), titles untouched. Build passes.
- **2026-12-09** — **AI visibility baseline report hosted; roadmap updated (no site change).** Report `shutter-envy-ai-visibility-dec-2026.html` (172,509 bytes, sha256 `29cd845b329f66f871c6cf3973aac02dc9373cec4e99ff69ffeea9d98c8f6e40`) hosted byte for byte on the Dotwall site behind its own PIN (dotwall-astro commit `df0cdc68`). Not on shutter-envy.co.uk; nothing in this repo's site changed. URL and PIN are held outside the repo. **Result (9 Dec, 45 answers):** named in **33 of 45** (ChatGPT 11/15, Google AI Mode 11/15, Copilot 11/15), first in 17, own site linked or cited in 32 of the 33. Strongest: Loughborough, made-to-measure shutters in Leicestershire, café-style shutters, French and bifold doors (first on all three engines). Gaps: made-to-measure blinds in Leicester (no engine), Derby (not named by ChatGPT, eighth of nine on Google), and the three buying questions where Google and Copilot cited the guides but did not name the company. Search Console in the report (8 Sep to 7 Dec, 91 days): 488,661 impressions, 2,136 clicks, CTR 0.44%, position 12.2 — a different window from the weekly 28-day reads. **Follow-ups logged as AI1–AI8** (new section above this changelog). Needs Mark: Derby appetite (AI2) and the £ ranges (AI3).
- **2026-12-07** — **Q3-4f done:** `/which-shutter-range-uk-buyers-guide/` — buyers guide to Montana, Hollywood, Boston, Georgia and Seattle. `/our-shutters/` materials block links to it. No URL/title/H1 change on existing pages.
- **2026-12-03** — **Blinds cost review day (due 3 Dec) + HC4 done.** **Act (no title change):** `/locations/` index regrouped into four coverage areas with a short blurb each, all 14 location cards kept, plus a free-survey block linking the plantation and blinds cost guides (HC4). GSC Web, last 28 vs previous 28 (`https___shutter-envy.co.uk_-Performance-on-Search-2026-12-03.xlsx`, not committed). UK clicks **598** vs 646; impressions **149,096** vs 129,760; position **13.7** vs 10.8 (impressions growing faster than ranking). **Blinds cost guide (Q3-3a):** **33** vs 29 clicks, 12,894 vs 11,545 impressions, position **7.14** vs 6.98, CTR 0.26% vs 0.25% (stretch target 0.7% not reached; title unchanged since 8 Oct). Proposed: close the Monitor as `no_change_justified` (position held, clicks flat to up, no evidence a title change would lift CTR at position 7; the blinds series is now complete). **Style hubs:** café **0** vs 0 clicks, 434 impressions, position **41.7** vs 32.2; faux wood **3** vs 0, position **29.6**; aluminium **2** vs 6, 1,013 impressions, position **28.2** vs 23.3; arched **1** vs 3, position **24.2** vs 19.0. Still none in the top 15, so no hub title rewrite (closing proposal from 26 Nov still stands). Café query `cafe style shutters` **1** vs 0 clicks at position **11.85**; the explainer post **3** vs 2 clicks, 6,096 impressions. **Leicester:** location page **0** vs 0 clicks, 259 impressions, position **47.0** vs 44.0; `shutters leicester` **2** vs 0 clicks at position **16.4**; `made to measure blinds in leicester` **4** vs 6 clicks. Leicester Monitor proposed to **16 Dec** (not recorded; MC sign-in blocked). **Watch (flagged since 26 Nov):** plantation cost guide **58** vs 142 clicks, 28,515 vs 36,838 impressions, position **13.45** vs 10.17 (page not edited since 2 Jun; footer still says last reviewed June 2026). `plantation shutters` **10** vs 3 clicks, 4,473 vs 7,634 impressions, position **16.4** vs 12.0. Cause unproven (page untouched, so likely SERP/rank movement; the older complete-guide post sits at position 30.6 with 10,789 impressions). Next step needs Mark: confirm the £ ranges are still right so we can mark it reviewed December. Bay window cost guide **95** vs 100 clicks (position 12.5 vs 9.9). New blinds guides: honeycomb **7** clicks, venetian **2**, duo **1**, vertical 130 impressions, roller 7 impressions (just indexed). **Leads** (ClearLine sheet, live export 3 Dec), 5 Nov to 2 Dec: **24** rows, all unique phones (23 Direct, 1 ChatGPT) vs **29** in the previous 28 days after removing 6 repeats and 1 test (previous: 6 Google, 2 ChatGPT, 1 Facebook, 1 Bing, 1 other search, rest Direct). Direct counted organic per standing assumption; note the sheet shows **0 Google-attributed** rows this period, so attribution may be dropping. Newest: 2 Dec Karen Middleton (NG31), 1 Dec Daniela Gravili (CV13, 2 windows), 1 Dec Clair (LE3, 6 windows).
- **2026-11-30** — **Q3-4e done:** `/roller-blinds-uk-buyers-guide/` — roller blinds buyers guide; completes the core blinds series (Venetian, honeycomb, duo, vertical, roller). `/our-blinds/` roller card now links to it. No URL/title/H1 change on existing pages.
- **2026-11-26** — **HC3 done:** `/news/` gets a fuller intro and a five-guide "Start Here" row; `/recent-work/` gallery now shows visible project captions with write-up links plus a "What these projects show" section (page went from ~158 to ~1,220 words). No URL/title/H1 change. Next proposed: **HC4** (`/locations/` index).
- **2026-11-26** — **Hub + Leicester review day (was 25 Nov).** GSC Web, last 28 vs previous 28 (`https___shutter-envy.co.uk_-Performance-on-Search-2026-11-26.xlsx`, not committed). UK clicks **631** vs 657; impressions **141,334** vs 126,595; position **12.5** vs 10.6. **Style hubs:** café `/cafe-style-shutters/` **0** vs 0 clicks, 541 vs 229 impressions, position **38.8** vs 32.0; faux wood `/faux-wood-shutters/` **3** vs 0, 979 impressions, position **27.9**; aluminium `/aluminium-plantation-shutters/` **6** vs 2, 816 impressions, position **24.6**; arched `/arched-window-shutters/` **2** vs 2, 753, position **20.6**. Query `cafe style shutters` **0** vs 1 click at position **11.4** (1,325 impressions); the older explainer post still owns it (**3** vs 6 clicks, **5,852** impressions, position **10.8**). **Leicester:** `/locations/shutters-in-leicester/` **0** clicks, 250 vs 236 impressions, position **38.3** vs 49.8 (after the 19 Nov merge 301s). **Act (no title change):** the café explainer post gets a clear "Ready to price café-style shutters?" block linking to the hub and Leicester (replacing two empty headings; `updatedDate` bumped), so the post that ranks can send readers to the page that sells. Hub titles untouched. **Proposed decisions (pending Boby/MC confirm):** close the hubs Monitor (no hub is top-15; do not rewrite titles), and extend Leicester to **16 Dec** to let the merge settle. **Watch:** plantation cost guide **75** vs 151 clicks, 28,973 vs 38,052 impressions, position **13.1** vs 9.3; `plantation shutters` **5** vs 5 clicks, 4,050 vs 8,300 impressions, position **14.1** vs 12.1 — no edit, flagged for next week. Blinds cost guide **33** vs 27 clicks, 12,640 impressions, position **7.3** (Monitor to **3 Dec** stands). `made to measure blinds in leicester` **10** vs 0 clicks (159 impressions, position 9.0). Tracked bifold guide **49** vs 52. Honeycomb **4**, duo **1**, vertical guide just indexed (15 impressions). **Leads** (ClearLine sheet, live export 26 Nov): last 28 days **27** rows (26 Direct, 1 ChatGPT in the sheet; Direct counted organic per standing assumption); since 19 Nov **5** (19 Nov x2, 23 Nov x2, 24 Nov).
- **2026-11-23** — **Q3-4d done:** `/vertical-blinds-uk-buyers-guide/` — vertical blinds buyers guide (patio doors / wide windows; Vogue headrail; £110–£180). 7 FAQs; 3 images in `public/images/blog/`; category `blinds`. `/our-blinds/` vertical card now links here. Remaining blinds series gap: plain roller (still covered via cost guide).
- **2026-11-19** — **Mark three-post merge shipped** (authorised by Mark). Deleted `/leicester-shutters-and-blinds-transform-your-home-with-style-and-innovation/`, `/shutters-blinds-north-leicestershire/`, `/window-blinds-vs-shutters-which-is-right-for-your-home/`. 301s → Leicester location (first two) and C7 comparison (third). Leicester page gained local-vs-online section + north village coverage; C7 `updatedDate` bumped. Categories cleaned. Closes Q3-1 merge blocker and C7 legacy 301.
- **2026-11-19** — **HC2 done:** `/our-blinds/` thickened with per-type price chips + guide links, 2026 planning price table, and blinds-vs-shutters decision block. No URL/title/H1 change. Next proposed: **HC3** (`/news/` + `/recent-work/` indexes).
- **2026-11-19** — Light check under hubs/Leicester Monitor to **25 Nov** and blinds cost to **3 Dec**, no commercial title rewrites. GSC Web, last 28 vs previous 28 (`https___shutter-envy.co.uk_-Performance-on-Search-2026-11-19.xlsx`, not committed). UK clicks **662** vs 597; impressions **137,129** vs 120,284; position **11.6** vs 10.4. Tracked bifold guide **52** vs 36 clicks. Blinds cost **30** vs 31 at position **7.5** — hold, do not revert. Aluminium buyers guide **19** vs 8. Café hub still **0** clicks; query `cafe style shutters` **0** clicks at position **10.5** (1,346 impressions). Leicester location still **0** clicks / 250 impressions at position **37**. ClearLine sheet: **8** form rows since 12 Nov (sheet Channel mostly Direct; one ChatGPT Where From 18 Nov). Mark three-post merge still open (closed later same day — see merge changelog above).
- **2026-11-16** — **Q3-4c done:** `/duo-roller-blinds-uk-buyers-guide/` — day-and-night / duo roller buyers guide (commercial blinds series after Venetian + honeycomb). 7 FAQs; £180–£300 from blinds cost guide; 3 images in `public/images/blog/`; category `blinds`. Next editorial candidate still open under Q3-4 (e.g. vertical blinds guide, or plain roller if volume warrants).
- **2026-11-12** — **HC1 done:** homepage plain-text commercial intro (see §9). Built page shows 1 H1, same title and canonical, all 19 links in the block resolve. Note: the Nov 5 check read `/` as ~48 words, but the built page carries ~1,900 words in `<main>`, so the checker probably read only the hero. Intro still closes the real gaps it flagged (blinds/awnings coverage, who runs the business, area). HC2–HC5 still proposed.

- **2026-11-12** — Light check under existing Monitors (export `https___shutter-envy.co.uk_-Performance-on-Search-2026-11-12.xlsx`, Web, last 28 vs previous 28; not committed). UK clicks **655** vs 580; impressions **136,784** vs 113,278; position **11.1** vs 10.4. Leicester location still **0** clicks (pos ~41). Style hubs still weak vs older posts for café/faux queries; aluminium hub **6** clicks this period. Blinds cost guide **31** vs 28 clicks at pos **7.2** — hold to **3 Dec**, do not revert. Tracked bifold guide **53** vs 21 clicks. Leads sheet: **6** new since 5 Nov (Direct-labelled); **34** since ~15 Oct. No title rewrites. Mark's three-post merge still open. Details in Metrics log.
- **2026-11-05** — **Helpful content check imported.** Mission Control run score **60/100** (5 Nov 2026, 12:36). 12 pages reviewed; UI counts **1** Helpful / **9** Needs work / **2** Not helpful (`/`, `/our-blinds/`). Site-wide: thin content on 7 pages; long sentences on 2. Full findings in **Appendix D**. Proposed HC1–HC5 backlog only — not recorded as decisions. Style hubs, Leicester and blinds cost guide were not in this sample. Evidence: Downloads `envy-pages.html`, `envy-sitewide.html` (not committed).
- **2026-11-05** — Leicester + blinds cost readout (export `https___shutter-envy.co.uk_-Performance-on-Search-2026-11-05.xlsx`, Web, last 28 days vs previous 28; not committed). UK clicks **646** vs 596; UK impressions **129,760** vs 114,712; UK position **10.8** vs 10.8. **Leicester (Q3-1):** `/locations/shutters-in-leicester/` still **0** clicks, 217 vs 265 impressions, position **44** vs 41.2 — not yet the top URL and not inside position 20. Query `shutters leicester` **0** clicks, 91 vs 172 impressions, position **12.1** vs 18.3 (site-level position improved; location page still weak). Prices checklist post 0 clicks, 373 vs 725 impressions, position 11.6 vs 18.1. **Proposed Monitor (review 25 Nov) with the style hubs — not recorded.** Do not rewrite the Leicester title before then. Mark's merge of the three older posts is still open. **Blinds cost guide (Q3-3):** `/how-much-do-made-to-measure-blinds-cost-uk-2026/` **29** vs 33 clicks, 11,545 vs 9,448 impressions, position **7.0** vs 6.6, CTR ~0.25% vs ~0.35% (still below the 0.7% stretch target). Position held (well inside the >2 drop rule); do not revert the title. **Proposed Monitor (review 3 Dec) — not recorded.** Style hubs stay on Monitor to **25 Nov** (already recorded 28 Oct). Tracked bifold guide **55** vs 7 clicks. **Leads (ClearLine sheet snapshot uploaded 30 Oct, counts only; not a Monitor CSV):** 8 Oct–29 Oct, excluding 1 test and repeat rows: **22** unique enquiries — 15 Direct traffic, 5 Organic Search, 1 Social, 1 Referral (sources: ~13 Direct, 4 Google, 2 ChatGPT, 1 Facebook, 1 Other search, 1 Bing). Most landed on `/contact/` or `/`. Snapshot has no Nov 1–5 rows.

- **2026-10-28** — Hub readout (export `https___shutter-envy.co.uk_-Performance-on-Search-2026-10-28.xlsx`, Web, last 28 days vs previous 28). UK clicks **646** (was 621), impressions **125,435** (was 120,734), position **10.6** (was 10.8). The four hubs are still not the pages Google shows for the main searches, and none are inside the top 15, so titles stay as they are (the 15 Oct un-clip was a bug fix, not a wording change). Café hub 0 clicks, 217 impressions, position 32.1 (was 37.1). Faux wood 0 clicks, 937 impressions, position 27.1 (was 26.1). Arched 2 clicks (was 3), position 19.5. Aluminium 2 clicks, 706 impressions (was 368), position **23.9** (was 10.2). The older posts still hold `cafe style shutters` (position 10.8, 1 click) and `faux wood shutters` (position 12.6, 1 click). Tracked bifold guide 50 clicks and the conservatory guide 14 clicks. **Monitor recorded** (review 25 Nov) on the style hubs. Do not rewrite the hub titles. Leicester stays 4 Nov (page position 50.2, was 37.5, 0 clicks). Blinds cost guide stays 5 Nov: 28 clicks (was 40), CTR 0.26% (was 0.39%), position 6.8 (was 6.7) — position held, clicks down; do not revert the title before 5 Nov. No leads export. Mark's merge of the three older posts is still open.
- **2026-10-22** — **Light check** (GSC export 22 Oct, last 28 days vs previous 28; no site change). Clicks 650 vs 711, impressions 151,396 vs 162,614; clicks on non-brand searches flat. The four style hubs still earn about 1 click each (aluminium hub impressions 11 → 933 at position 17.6; faux wood 843 at 26.6; arched 620 at 19.3; café 178 at 30.9). Growth comes from two newer posts: the tracked bifold shutters guide (0 → 36 clicks, 3,479 impressions) and the conservatory shutters guide (0 → 10). Only about 4 days of data since the 15 Oct title fix, so no CTR read yet. Review dates unchanged: hubs 28 Oct, Leicester 4 Nov, blinds cost guide 5 Nov. Logged retrospectively: 20 Oct (`f950cce`) sash window buyer's guide and two October install case studies.
- **2026-10-15** — **Q3-5 done:** titles and descriptions no longer clipped with "…" (50 of 158 pages affected since 19 Aug, `2cba188`). `normalizeTitle()` / `normalizeDescription()` output in full and warn at build when over 60 / 160 chars; filler title padding removed; optional `seoTitle` frontmatter added and used on 23 pages with titles > 70 chars. Review-locked pages (4 hubs, Leicester location, blinds cost guide) not reworded — hubs only lose the "…". Note for the 28 Oct hub readout: hub titles un-clipped 15 Oct (bug fix, wording unchanged).
- **2026-10-12** — **Q3-4a/Q3-4b:** fortnightly post `/shutter-louvre-sizes-uk-guide/` published; 7 recent-work install posts published with Recent Work tiles (Lowdham, Whitwick, Market Harborough, Radcliffe-on-Trent, Barwell, Anstey, Wymondham).
- **2026-10-08** — **Q3-3a done:** blinds cost guide `/how-much-do-made-to-measure-blinds-cost-uk-2026/` title/description/H1 rewritten to match "how much do blinds cost (per window / fitted)" searches; baseline 88 clk / 22.7k impr / CTR 0.4% / pos 6.6; review 2026-11-05 (target CTR ≥ 0.7%, revert if pos drops > 2 or clicks fall). Q3-1 done date corrected 2026-09-28 → 2026-10-07 (`4d7c6af`).
- **2026-10-07** — **Q3-1 done** (`4d7c6af`; originally logged as 2026-09-28): `/locations/shutters-in-leicester/` made the single target for "shutters (in) Leicester" / "window shutters Leicester" — new title/meta/H1, stronger local body, 5 refreshed FAQs; prices post, North Leics post and Portchester page retitled away from the head term (no URL changes); 4 new descriptive-anchor links into the location page. Merge candidates logged for Mark. Next Act: **Q3-2** hub reinforcement.
- **2026-09-23** — **A12 done:** Q3 GSC close from Sep-9 export (clicks 1,898 / impr 356,288 / CTR 0.53%); Metrics log row appended; Phase 4 §6.4 + todos `Q3-1`…`Q3-4` opened; A2/A3/A7/A10/A11 marked rolled-over. Next Act: **Q3-1** Leicester CTR pass.
- **2026-09-16** — **A5 + A6 done:** HowTo / VideoObject schema on three qualifying posts only (install day, survey-to-install process, automated-blinds video); mobile phone-tap CTA after first blog H2. Next up: off-repo **A2** citation parity, or **A12** Q3 review.
- **2026-09-09** — **A4 done:** `ItemList` JSON-LD on `/news/` — new `itemList()` builder; newest-first list of all posts (name + URL) with BreadcrumbList. Next up: off-repo **A2** citation parity, or **A12** Q3 review with a fresh GSC export.
- **2026-09-03** — **A9 done:** topical "see also" on blog posts — `ArticleLayout` prefers same-category siblings via `blog-categories.ts`, then fills with newest elsewhere; heading `More in {category}`. Next up: **A4** ItemList on `/news/`, or off-repo **A2** citation parity.
- **2026-08-05** — **A1 done:** GBP optimisation pass — NAP parity, Products catalog + photos, profile photos, description rewrite, category tidy (Blinds shop primary + Awning supplier; Home Automation removed), motorised-bifold Update scheduled. Q&A seeding dropped (Google removed public Q&A). Next up: **A2** citation parity audit, or in-repo **A4** ItemList on `/news/`.
- **2026-08-03** — **C11 done:** `/motorised-blinds-for-bifold-doors-uk-buyers-guide/` — motorised bifold blinds buyer’s guide targeting Appendix A.21; differentiates BlindScreen® / rollers / shutters; 2026 costs; 7 FAQs; real install photography. Phase 2 content items complete. Next up: Phase 3 (A1 GBP onwards).
- **2026-07-28** — **C3 done:** `/aluminium-plantation-shutters/` commercial hub — page content, route, Service + FAQPage JSON-LD, Products mega + footer + site map, internal links from aluminium guide, Portchester product page, faux-wood hub, our-shutters, location sidebar, complete UK guide, French-door + uPVC posts. Uses existing S-Craft/Portchester photography. Targets Appendix A aluminium cluster (~760 impr). **C11** bifold/motorised blog still pending. Next up: C11 (prefer refresh existing slug if one fits).
- **2026-07-22** — **C4, C5, C6, C8, C10, C12 done:** `/arched-window-shutters/` hub; Leicester + Market Harborough location thickeners (postcodes/FAQs/bays); complete UK guide + wood-vs-faux refreshes; `/locations/shutters-derby/` + `/locations/shutters-derbyshire/`. **C3** aluminium hub and **C11** bifold blog still pending. Next up: C3 `/aluminium-plantation-shutters/`.
- **2026-07-16** — **C2 done:** `/faux-wood-shutters/` commercial hub — page content, route, Service + FAQPage JSON-LD, Products mega + footer + site map, /our-shutters/ materials CTA, internal links from three faux-wood/MDF posts. Targets Appendix A.2 `faux wood shutters` (1,760 impr / pos 15.20). Next up: Phase 2 — C3 `/aluminium-plantation-shutters/` hub.
- **2026-07-06** — **C7 done:** `/shutters-vs-blinds-honest-uk-comparison-2026/` — honest shutters vs blinds comparison for UK homeowners; 7 FAQs, room-by-room Leicestershire table, cost-over-time section; real S-Craft + Shutter Envy install photography (no AI). Targets Appendix A.11 `shutters vs blinds` (689 impr / pos 24.79). Legacy `/window-blinds-vs-shutters-which-is-right-for-your-home/` retained pending merge decision.
- **2026-06-30** — **C1 signed off:** `/cafe-style-shutters/` image pass — replaced WP AI/stock room photos with S-Craft manufacturer photography from `public/wp-content/uploads/2025/02/` (living room, kitchen, bay install, tier-on-tier period room). Mark validation pending before publish/indexing push.
- **2026-06-30** — **C1 done:** new commercial hub `/cafe-style-shutters/` — page content, route, Service + FAQPage JSON-LD, Products mega + footer nav, 301 from legacy `/shutter-installation/cafe-style-shutters/`, internal links from 7 existing posts + /our-shutters/ café-style card. **A8 complete:** sixth editorial post `/do-shutters-reduce-noise-uk-honest-guide/` shipped. Next up: Phase 2 — C2 `/faux-wood-shutters/` hub.
- **2026-06-30** — **F12 done:** sitemap submitted, priority URLs confirmed indexed, rich-results validation passed. **Phase 1 complete** (11 done, 1 dropped). Next up: Phase 2 — C1 `/cafe-style-shutters/` hub.
- **2026-06-24** — **F9 dropped:** team decision to keep the existing GSC **URL-prefix** property `https://shutter-envy.co.uk/` as the sole Search Console property. Domain property (`shutter-envy.co.uk` via DNS TXT) will not be added. §4.2 updated. F12 unblocked — sitemap submission and URL inspection can proceed in the URL-prefix property without DNS changes. Bing Webmaster Tools noted as optional, no longer part of F9.
- **2026-06-17** — **Fifth A8 editorial post shipped:** `/bay-window-shutters-cost-uk-2026-guide/` — A8 seeded topic `bay window shutters cost 2026`. Dedicated commercial hub for the highest-volume window shape in Leicestershire period stock (Victorian/Edwardian splay bays, 1930s box bays). Complements the bay subsection in C9 cost guide without cannibalising — this URL targets bay-specific cost queries directly. Includes 7 FAQs, TL;DR price ranges by bay type (splay/box/bow), per-panel pricing explainer, material comparison table, style cost deltas, quote checklist, red flags on cheap quotes. Three new images: hero (three-panel splay bay), splay vs box comparison, tier-on-tier on Leicester terrace bay. Registered in `blog-categories.ts` as `bay-windows`. Internal links to /our-shutters/, cost guide, MDF guide, aluminium guide, tier-on-tier comparison, /bay-window-shutters-installed/, Leicester and Loughborough location pages.
- **2026-06-16** — **Fourth A8 editorial post shipped:** `/are-aluminium-shutters-worth-it-uk-buyers-guide/` directly targets Appendix A.25 `aluminium shutters` (471 impr / pos 19.74 — end of page 2, close enough to push to page 1 with a dedicated educational hub). Completes a coherent "honest verdict" trilogy (MDF / faux wood / aluminium) across the shutter material spectrum. Strategic role: educational hub that feeds the commercial `/portchester-aluminium-shutters-leicester/` product page rather than cannibalising it. Includes 7 FAQs (FAQPage rich-result eligibility), TL;DR, material explainer with cross-section image, room-by-room verdict, explicit "aluminium vs roller shutters" section to disambiguate a known consumer confusion, 2026 cost ranges, "what to ask the surveyor" checklist. Three new images in `public/images/blog/`: hero (warm-white aluminium plantation in a UK living room — emphasises "plantation look preserved"), louvre cross-section comparison (visualises hollow aluminium extrusion vs solid faux wood core), and anthracite aluminium on French doors (the security + style use case). Internal links to /our-shutters/, /portchester-aluminium-shutters-leicester/, /how-much-do-plantation-shutters-cost-a-complete-uk-price-guide/, /are-mdf-shutters-any-good-honest-uk-verdict/, /the-difference-between-wooden-and-faux-wood-shutters/, /locations/shutters-in-leicester/, /locations/shutters-in-loughborough/.
- **2026-06-09** — **Second A8 editorial post shipped:** `/are-mdf-shutters-any-good-honest-uk-verdict/` directly targets Appendix A.7 `mdf shutters` (968 impr / pos 48.49 / 0% CTR — the highest-headroom unaddressed query in Appendix A). Honest-broker editorial stance: MDF is fine in dry low-traffic rooms, wrong in moisture-heavy ones, price gap to faux wood smaller than buyers expect, lifespan gap bigger than buyers expect. Strategic outcome: qualifies cheap shoppers out, upsells the rest to faux wood (better margin), positions Shutter Envy as honest at the same time. Registered in `src/data/blog-categories.ts` as `guides`. Includes 7 FAQs (FAQPage rich-result eligibility), TL;DR, MDF construction explainer, room-by-room verdict, price-gap reality check, lifespan field data, "what to ask the surveyor" checklist. Three new images in `public/images/blog/`: hero (MDF in a mid-market UK living room), louvre cross-section comparison (visualises the construction difference between MDF and faux wood without needing a label), and a low-humidity bedroom (the room MDF was made for). Internal links to /our-shutters/, /the-difference-between-wooden-and-faux-wood-shutters/, /how-much-do-plantation-shutters-cost-a-complete-uk-price-guide/, /can-your-shutters-survive-the-bathroom/, /locations/shutters-in-leicester/. **Note:** an earlier draft for 2026-06-09 (sash windows) was scrapped pre-publish — client flagged the topic as too specialist a promise.
- **2026-06-04** — **First A8 editorial post shipped early:** `/shutter-blinds-explained-uk-guide/` targets the `shutter blinds` cluster (Appendix A.23, 481 impr / pos 29 / 0% CTR). Registered in `src/data/blog-categories.ts` as a `guides` post. Includes 7 FAQs (FAQPage rich-result eligibility), TL;DR block, by-room decision guide, internal links to /our-shutters/, /our-blinds/, the cost guide, and two location pages.
- **2026-06-02** — Phase 2 begins: **C9 shipped early** (cost-guide refresh). Added at-a-glance pricing block, dedicated bay-window section, 8 cost-focused FAQs (FAQPage rich-result eligibility), and refresh stamp. F9/F12 still blocked on DNS access — moved on to on-repo content work in the meantime.
- **2026-05-28** — Phase 1 execution pass: F1, F2, F3, F4, F5, F6, F7, F8, F10, F11 shipped (10 of 12). F9 and F12 are off-repo — step-by-step instructions added below. Also: fixed live horizontal scroll on desktop (`body { overflow-x: clip }` in `src/styles/global.css`; removed redundant `width: 100vw` from `.bs-difference` and `.bs-form` in `src/pages/blindscreen/index.astro`).
- **2026-05-28** — Roadmap created. Baseline metrics seeded from `~/Downloads/https___shutter-envy.co.uk_-Performance-on-Search-2026-05-28.xlsx`. Two policy decisions captured: (a) new commercial hubs approved (Cafe-style, Faux Wood, Aluminium Plantation, Arched Window), (b) Derby/Derbyshire location coverage approved. No source files modified in this pass.

---

## F9 — GSC property (dropped) + optional Bing Webmaster Tools

**Status: dropped 2026-06-24.** The team will use the existing Google Search Console **URL-prefix** property `https://shutter-envy.co.uk/` only. A separate Domain property is not required — all live traffic 301s to this canonical HTTPS apex, so day-to-day reporting is accurate.

**What this means in practice:**
- All GSC exports, sitemap submission, and URL inspection use `https://shutter-envy.co.uk/` as the active property.
- No DNS TXT record needed for Google verification.
- Proceed directly to **F12** (sitemap + indexing requests).

### F9 (optional) — Bing Webmaster Tools

Bing also powers DuckDuckGo and Yahoo. This is **optional** and no longer blocks Phase 1.

1. Go to [Bing Webmaster Tools](https://www.bing.com/webmasters) and sign in.
2. Click **Add a site** → **Import from Google Search Console** (imports the verified `https://shutter-envy.co.uk/` property).
3. *(Fallback)*: add manually with DNS TXT verification.
4. Submit sitemap: `https://shutter-envy.co.uk/sitemap-index.xml`.

---

## F12 — Step-by-step: Submit sitemap + request indexing on top product pages

Use the **`https://shutter-envy.co.uk/` URL-prefix property** in Google Search Console.

### F12.1 — Submit the sitemap in Google Search Console

1. Open Search Console → select **`https://shutter-envy.co.uk/`** (URL-prefix property).
2. Left nav → **Indexing → Sitemaps**.
3. In the "Add a new sitemap" field, paste exactly: `sitemap-index.xml` (the prefix `https://shutter-envy.co.uk/` is added automatically).
4. Click **Submit**.
5. Confirm status reads **Success** within a few seconds. The **Discovered URLs** count should match (or be slightly higher than) the page count in this repo. If it reads 0 or **Couldn't fetch**, open the sitemap URL in the browser first to confirm it returns XML — then re-submit.

### F12.2 — Request indexing on the top product/commercial pages

This nudges Google to re-crawl pages where you've just shipped schema or snippet changes. Do these one at a time — Google rate-limits the **URL inspection** tool to ~10 manual requests per day.

For **each** of the URLs below:

1. Search Console → **URL inspection** (the search bar at the top).
2. Paste the URL.
3. If it says "URL is on Google" but flags an old version, click **Request indexing** (top-right of the inspection panel).
4. If it says "URL is not on Google", still click **Request indexing**. Wait for the "Testing live URL" check to complete (~30 seconds).
5. You'll see "Indexing requested" — that's it. Don't refresh; don't repeat the same URL the same day.

Submit in this order — the highest-impact pages first:

1. `https://shutter-envy.co.uk/` (homepage — picks up the new `AggregateRating`)
2. `https://shutter-envy.co.uk/reviews/` (also picks up `AggregateRating`)
3. `https://shutter-envy.co.uk/our-shutters/` (new `Service` schema + better internal links from locations)
4. `https://shutter-envy.co.uk/our-blinds/` (new `Service` schema)
5. `https://shutter-envy.co.uk/awnings/` (new `Service` schema)
6. `https://shutter-envy.co.uk/blind-motorisation/` (new `Service` schema)
7. `https://shutter-envy.co.uk/blindscreen/` (new `Service` schema)
8. `https://shutter-envy.co.uk/portchester-aluminium-shutters-leicester/` (new `Service` schema)
9. `https://shutter-envy.co.uk/british-made-shutters/` (new `Service` schema)
10. `https://shutter-envy.co.uk/locations/shutters-in-charnwood/` (H1 fix + new services sidebar)

You'll hit the daily cap after ~10. If you want to push more, the remaining can wait 24h — submit the top-5 F1 snippet-polish blog posts on day 2:

11. `https://shutter-envy.co.uk/how-much-do-plantation-shutters-cost-a-complete-uk-price-guide/`
12. `https://shutter-envy.co.uk/are-window-shutters-worth-it-your-complete-guide-to-cost-value-and-style/`
13. `https://shutter-envy.co.uk/the-difference-between-wooden-and-faux-wood-shutters/`
14. `https://shutter-envy.co.uk/the-complete-uk-guide-to-plantation-shutters/`
15. `https://shutter-envy.co.uk/what-are-cafe-style-shutters-and-what-is-the-point-of-them/`

### F12.3 — Validate the new schema

While you're in Search Console, do one sanity check with Google's Rich Results Test:

1. Open [https://search.google.com/test/rich-results](https://search.google.com/test/rich-results).
2. Test each of these URLs once (these have new structured data):
   - `https://shutter-envy.co.uk/our-shutters/` → should detect `Service`, `BreadcrumbList`, `LocalBusiness`, `WebSite`, `WebPage`.
   - `https://shutter-envy.co.uk/reviews/` → should detect `AggregateRating` plus the breadcrumb.
   - `https://shutter-envy.co.uk/` → should detect `AggregateRating` on the LocalBusiness.
   - `https://shutter-envy.co.uk/locations/shutters-in-leicester/` → confirms the per-location og:image fallback hasn't broken anything; you should see `LocalBusiness`, `BreadcrumbList`, `FAQPage`.
3. If any test surfaces a warning (not error), screenshot it and add a note under that ID in this file. Errors mean roll back — but everything here is additive, so this is unlikely.

**Expected outcome:** within 7–14 days, the homepage and `/reviews/` should start showing a star rating in the SERP, and the product pages should be eligible for an enhanced Service-type snippet. Tick `F12` as done in the todo list above and add a one-line note under the appropriate KPI bucket in §K3.

---

## Appendix A — Top 25 opportunity queries

Source: GSC, 90 days ending 2026-05-26. "Current landing" is the page receiving the most impressions for that query today (or `—` if none). Numbers are real, not estimates.

- **A.1 plantation shutters** — 2,696 impr · 0.07% · pos 21.10 → `/the-complete-uk-guide-to-plantation-shutters/`. **Gap:** title and intro do not lead with commercial intent.
- **A.2 faux wood shutters** — 1,760 impr · 0.28% · pos 15.20 → `/faux-wood-shutters/` (hub shipped `C2`). **Gap:** monitor rankings/CTR post-indexing; legacy blogs `/the-difference-between-wooden-and-faux-wood-shutters/` and `/are-faux-wood-shutters-any-good-durability-cost-honest-verdict/` remain educational layer (`C10` still pending for wood-vs-faux refresh).
- **A.3 plantation shutters cost** — 1,609 impr · 0.00% · pos 18.05 → `/how-much-do-plantation-shutters-cost-a-complete-uk-price-guide/`. **Gap:** cost table buried; meta description does not reassure on price (`C9`).
- **A.4 cafe style shutters** — 1,446 impr · 0.07% · pos 32.06 → `/cafe-style-shutters/` (hub shipped `C1`). **Gap:** monitor rankings/CTR post-indexing; legacy blog `/what-are-cafe-style-shutters-and-what-is-the-point-of-them/` remains educational layer.
- **A.5 cafe shutters** — 1,245 impr · 0.00% · pos 30.59 → `/cafe-style-shutters/`. **Gap:** same as A.4 (`C1` shipped).
- **A.6 plantation shutters uk** — 1,001 impr · 0.10% · pos 16.33 → `/the-complete-uk-guide-to-plantation-shutters/`. **Gap:** UK-specific signals missing (`C8`).
- **A.7 mdf shutters** — 968 impr · 0.00% · pos 48.49 → `/from-mdf-to-hardwood-choosing-the-right-shutter-material/`. **Gap:** title and content under-targeted for MDF.
- **A.8 shutters near me** — 907 impr · 0.33% · pos 15.86 → `/our-shutters/`. **Gap:** insufficient location reinforcement; depends on `F7`/`C5`.
- **A.9 shutters leicester** — 836 impr · 0.60% · pos 20.93 → `/locations/shutters-in-leicester/`. **Gap:** page itself ranks pos 31 (`C5`).
- **A.10 blinds leicester** — 807 impr · 0.37% · pos 13.26 → `/locations/shutters-in-leicester/`. **Gap:** location page is shutter-centric; needs blinds section (`C5`).
- **A.11 shutters vs blinds** — 689 impr · 0.00% · pos 24.79 → `/shutters-vs-blinds-honest-uk-comparison-2026/` (shipped `C7`). **Gap:** monitor CTR. Legacy `/window-blinds-vs-shutters-which-is-right-for-your-home/` 301'd to C7 on 2026-11-19 (Mark approved).
- **A.12 what are plantation shutters** — 615 impr · 0.00% · pos 12.24 → `/the-complete-uk-guide-to-plantation-shutters/`. **Gap:** intro doesn't earn the click (`C8`).
- **A.13 are wood shutters better than faux wood** — 562 impr · 0.00% · pos 3.07 → `/the-difference-between-wooden-and-faux-wood-shutters/`. **Gap:** pure snippet rewrite (`C10`).
- **A.14 arched window shutters** — 558 impr · 0.00% · pos 13.33 → `/bespoke-arched-window-shutters-shutter-envy-leicestershire/`. **Gap:** no commercial hub (`C4`).
- **A.15 how much do shutters cost** — 556 impr · 0.18% · pos 14.69 → `/how-much-do-plantation-shutters-cost-a-complete-uk-price-guide/`. **Gap:** target term is "shutters" not "plantation shutters" (`C9`).
- **A.16 how long do faux wood shutters last** — 548 impr · 0.00% · pos 4.55 → `/the-difference-between-wooden-and-faux-wood-shutters/`. **Gap:** snippet rewrite (`C10`).
- **A.17 are faux wood shutters any good** — 540 impr · 0.19% · pos 1.54 → `/are-faux-wood-shutters-any-good-durability-cost-honest-verdict/`. **Gap:** ranks #1 but ~0% CTR — title competes with image carousels (`F1`).
- **A.18 shutters derby** — 522 impr · 0.19% · pos 57.72 → none. **Gap:** no Derby page (`C12`).
- **A.19 made to measure blinds in leicester** — 520 impr · 0.00% · pos 16.84 → `/locations/shutters-in-leicester/`. **Gap:** location page lacks blinds detail (`C5`).
- **A.20 are faux wood shutters expensive** — 510 impr · 0.00% · pos 4.27 → `/are-faux-wood-shutters-any-good-durability-cost-honest-verdict/`. **Gap:** add a "price honesty" section (`C10` + `F1`).
- **A.21 motorised blinds for bifold doors** — 503 impr · 0.20% · pos 24.03 → `/motorised-blinds-for-bifold-doors-uk-buyers-guide/` (hub shipped `C11`). **Gap:** monitor rankings/CTR; legacy `/automated-blinds-for-bifold-doors-stylish-smart-practical/` retained and links to new guide.
- **A.22 automated blinds** — 489 impr · 0.00% · pos 38.80 → `/automated-blinds-the-smart-way-to-add-comfort-to-your-home/`. **Gap:** consider redirect into `/blind-motorisation/` if the post is thin.
- **A.23 shutter blinds** — 481 impr · 0.00% · pos 28.58 → `/our-shutters/`. **Gap:** no hybrid product page; consider an FAQ-style section.
- **A.24 are shutters blackout** — 480 impr · 0.00% · pos 16.81 → `/are-plantation-shutters-blackout-bedroom-shutter-guide/`. **Gap:** newly published, monitor.
- **A.25 aluminium shutters** — 471 impr · 0.00% · pos 19.74 → `/aluminium-plantation-shutters/` (hub shipped `C3`). **Gap:** monitor rankings/CTR; educational layer `/are-aluminium-shutters-worth-it-uk-buyers-guide/`; product layer `/portchester-aluminium-shutters-leicester/`.

## Appendix B — Page inventory (route → source file)

Locations slugs are intentionally inconsistent (`CLAUDE.md` §3). Do not normalise.

### Marketing & service routes

- `/` → `src/pages/index.astro` + `src/content/pages/home.md`
- `/about/` → `src/pages/about/index.astro` + `src/content/pages/about.md`
- `/aluminium-plantation-shutters/` → `src/pages/aluminium-plantation-shutters/index.astro` + `src/content/pages/aluminium-plantation-shutters.md`
- `/arched-window-shutters/` → `src/pages/arched-window-shutters/index.astro` + `src/content/pages/arched-window-shutters.md`
- `/awnings/` → `src/pages/awnings/index.astro` + `src/content/pages/awnings.md`
- `/blind-motorisation/` → `src/pages/blind-motorisation/index.astro` + `src/content/pages/blind-motorisation.md`
- `/blindscreen/` → `src/pages/blindscreen/index.astro` + `src/content/pages/blindscreen.md`
- `/brand/` → `src/pages/brand/index.astro` (noindex)
- `/british-made-shutters/` → `src/pages/british-made-shutters/index.astro` + `src/content/pages/british-made-shutters.md`
- `/cafe-style-shutters/` → `src/pages/cafe-style-shutters/index.astro` + `src/content/pages/cafe-style-shutters.md`
- `/contact/` → `src/pages/contact/index.astro` + `src/content/pages/contact.md`
- `/faux-wood-shutters/` → `src/pages/faux-wood-shutters/index.astro` + `src/content/pages/faux-wood-shutters.md`
- `/news/` → `src/pages/news/[...page].astro`
- `/our-blinds/` → `src/pages/our-blinds/index.astro` + `src/content/pages/our-blinds.md`
- `/our-shutters/` → `src/pages/our-shutters/index.astro` + `src/content/pages/our-shutters.md`
- `/our-shutters/colour-swatches/` → `src/pages/our-shutters/colour-swatches.astro` + `src/content/pages/colour-swatches.md`
- `/portchester-aluminium-shutters-leicester/` → `src/pages/portchester-aluminium-shutters-leicester/index.astro` + `src/content/pages/portchester-aluminium-shutters-leicester.md`
- `/privacy/` → `src/pages/privacy/index.astro` + `src/content/pages/privacy.md`
- `/recent-work/` → `src/pages/recent-work/index.astro` + `src/content/pages/recent-work.md`
- `/reviews/` → `src/pages/reviews/index.astro` + `src/content/pages/reviews.md`
- `/site-map/` → `src/pages/site-map/index.astro` + `src/content/pages/site-map.md`
- `/terms/` → `src/pages/terms/index.astro` + `src/content/pages/terms.md`

### Location routes (all via `src/pages/locations/[slug]/index.astro`)

- `/locations/` → `src/pages/locations/index.astro`
- `/locations/shutters-birstall/` → `src/content/locations/shutters-birstall.md`
- `/locations/shutters-groby/` → `src/content/locations/shutters-groby.md`
- `/locations/shutters-in-barrow-upon-soar/` → `src/content/locations/shutters-in-barrow-upon-soar.md`
- `/locations/shutters-in-charnwood/` → `src/content/locations/shutters-in-charnwood.md`
- `/locations/shutters-in-leicester/` → `src/content/locations/shutters-in-leicester.md`
- `/locations/shutters-in-loughborough/` → `src/content/locations/shutters-in-loughborough.md`
- `/locations/shutters-in-quorn/` → `src/content/locations/shutters-in-quorn.md`
- `/locations/shutters-in-rothley/` → `src/content/locations/shutters-in-rothley.md`
- `/locations/shutters-in-syston/` → `src/content/locations/shutters-in-syston.md`
- `/locations/shutters-market-harborough/` → `src/content/locations/shutters-market-harborough.md`
- `/locations/shutters-melton-mowbray/` → `src/content/locations/shutters-melton-mowbray.md`
- `/locations/shutters-sileby/` → `src/content/locations/shutters-sileby.md`

### Blog routes (77 posts, all via `src/pages/[slug]/index.astro`)

Every file in `src/content/blog/*.md` renders at root level (`/<slug>/`) per `CLAUDE.md` §2. Top-10 by impressions (90d):

- `/how-much-do-plantation-shutters-cost-a-complete-uk-price-guide/` (14,824 impr, pos 12)
- `/are-window-shutters-worth-it-your-complete-guide-to-cost-value-and-style/` (13,225 impr, pos 16)
- `/the-difference-between-wooden-and-faux-wood-shutters/` (12,314 impr, pos 13)
- `/the-complete-uk-guide-to-plantation-shutters/` (12,196 impr, pos 23)
- `/what-are-cafe-style-shutters-and-what-is-the-point-of-them/` (7,090 impr, pos 21)
- `/shutters-vs-blackout-blinds-for-noise-which-is-best-for-your-sleep/` (5,547 impr, pos 16)
- `/how-shutters-can-help-reduce-street-noise/` (4,634 impr, pos 12)
- `/how-to-choose-the-right-colour-shutter-for-your-room/` (4,290 impr, pos 11)
- `/portchester-aluminium-shutters-leicester/` (3,688 impr, pos 31)
- `/choosing-the-perfect-style-full-height-vs-tier-on-tier-shutters/` (3,687 impr, pos 11)

Remaining 67 posts are listed at `src/content/blog/` (filenames are slugs verbatim).

## Appendix C — GSC export storage

GSC exports live in `~/Downloads/` on the maintainer's machine and are **never committed** to the repository.

- 2026-09-09 export (A12 Q3 close / Metrics log 2026-09-23): `~/Downloads/https___shutter-envy.co.uk_-Performance-on-Search-2026-09-09.xlsx` (Web · 2026-06-07 → 2026-09-06). Parsed 2026-09-09; **re-download before next brand/non-brand K1** if the local file is gone. Do **not** use other-domain exports (e.g. shutterlab.uk).
- 2026-05-28 export (used to seed §3.5 and Appendix A): `~/Downloads/https___shutter-envy.co.uk_-Performance-on-Search-2026-05-28.xlsx`. Sheets present: Chart, Queries, Pages, Countries, Devices, Search appearance, Filters.
- 2026-05-19 export (earlier reference): `~/Downloads/https___shutter-envy.co.uk_-Performance-on-Search-2026-05-19.xlsx`.

Future monthly exports follow the same naming pattern. When refreshing K1 in the Metrics log, drop the new file into `~/Downloads/`, run the analysis, and append a new dated row.

## Appendix D — Helpful content check (2026-11-05)

Imported from Mission Control Helpful content for Shutter Envy. Overall score **60 /100** (Score · 5 Nov 2026, 12:36). Pages reviewed: **12** (1 blog-like). UI verdicts: **1** Helpful · **9** Needs work · **2** Not helpful. AI reviews: on.

Finding titles and Fix lines come from the run. The **AI fix prompt** button text is not stored in the saved HTML. Evidence (Downloads, not committed): `envy-pages.html`, `envy-sitewide.html`.

**Not in this sample:** style hubs (café / faux wood / arched / aluminium), `/locations/shutters-in-leicester/`, or the blinds cost guide — those stay on their recorded Monitors (**25 Nov** hubs + Leicester; **3 Dec** blinds).

### Site-wide patterns (2)

- **Medium — Thin content** (7 pages): Add more useful detail: what the service includes, who it is for, prices or price ranges, process, area covered, and FAQs.
- **Low — Long sentences** (2 pages): Aim for 15 to 20 words a sentence so it reads easily on a phone.

### Site-wide themes (from per-page High/Medium findings)

1. **Homepage is too thin** — `/` scored Not helpful (~48 words); needs clear offer, coverage, proof and CTA without fighting the commercial posts that already earn clicks.
2. **Product/hub shells are light** — `/our-blinds/`, `/news/`, `/locations/`, `/recent-work/` and `/site-map/` need more who-for / what-you-get detail or should lean harder into linking out to deep guides.
3. **Stronger service pages exist** — BlindScreen and awnings Need work but have real length; `/brand/` scored Helpful (treat cautiously given short extract).
4. **Reviews and contact are mid** — usable length, still room for clearer next steps and first-hand proof.

### Pages reviewed

| Score | Path | Words | Verdict | Top High fixes |
|------:|------|------:|---------|----------------|
| 33 | `/` | 48 | Not helpful | Main content covers only shutters, not blinds or awnings — Add short sections for blinds and awnings to match the title. Each should have two or three sentences and a link to its page, so t; No first-hand experience or local proof — Add real fitted jobs in Leicester and nearby towns, with photos, room types and named areas. Include two or three customer reviews; No information on who runs the business or why to trust them — Add a short 'About us' block. Cover the owner's name, years fitting shutters, whether they are local and independent, warranties o |
| 38 | `/news/` | 56 | Needs work | Main content is almost empty for a news hub — List every recent article with a title, a one-line summary, the date and the category, so visitors can scan the full archive on th; Featured post dated 2 November 2026 looks wrong — Check the publish date. If it is a typo or a future date, correct it, because a wrong date undermines trust and freshness signals |
| 41 | `/our-blinds/` | 83 | Not helpful | Page promises a full blinds range but shows only roller blinds — Add a short section for each blind type sold (vertical, Venetian, Roman, pleated, Perfect Fit, day and night). For each, give what; No pricing or cost guidance — Add typical price ranges, for example 'roller blinds from £X per window, motorised from £Y'. Explain what affects cost and say tha; No first-hand proof of local work — Add captioned photos of real installs with the town named (e.g. 'Motorised blackout rollers, Market Harborough kitchen'), plus two |
| 57 | `/recent-work/` | 161 | Needs work | Photos lack captions or project details — Add a short caption to each project: town, room, window type, product (e.g. full-height tier-on-tier shutters), material, colour a; Real detail pushed off to the News page — Group the photos into project cards with a two- or three-line summary on this page, and link each card to its News write-up. Visit |
| 58 | `/about/` | 544 | Needs work | Stat counters show 0+ Happy Customers, 0+ 5-Star Reviews and 0 Years — Fix the counter script so the real numbers show in the HTML without JavaScript, e.g. '15+ years', 'X happy customers', 'X five-sta; No proof or first-hand evidence — Add two or three short case studies with real photos of Loughborough-area installs (e.g. 'Tier-on-tier shutters for a Victorian te |
| 60 | `/locations/` | 121 | Needs work | No clear service radius or boundary — Add one plain sentence such as 'We cover roughly 30 miles from Melton Mowbray, including Rutland, south Nottinghamshire and east D |
| 66 | `/reviews/` | 677 | Needs work | Review snippets are cut to a single vague line — Show two or three sentences of each review in full, especially ones that mention the room, shutter type, timescale or town. For ex |
| 67 | `/site-map/` | 113 | Needs work | — |
| 69 | `/awnings/` | 730 | Needs work | Six benefit headings have no supporting text — Add two or three sentences under each heading. Examples: what sizes you can make, the fabric brands you use, how the Somfy wind se; No price guidance — Add a 'How much does an awning cost?' section. Give typical fitted price ranges for each model at common widths, say what changes  |
| 71 | `/contact/` | 435 | Needs work | Quote form may not load, and the fallback is weak — Make sure the form renders without a 'Click here' fallback. If a fallback is needed, link straight to a working form page or a mai |
| 73 | `/blindscreen/` | 1364 | Needs work | No price guidance at all — Add typical price ranges, e.g. 'a standard bedroom window usually costs £X–£Y and a 3-panel bifold £X–£Y'. Use real recent jobs an; Energy claims are inconsistent and weakly sourced — The FAQ says 'independently proven' but the table says 'industry sources including the BBSA'. Name the actual test or report, link |
| 92 | `/brand/` | 29 | Helpful | No findings listed |

### Proposed backlog

| ID | Action | Priority | Status |
|----|--------|----------|--------|
| HC1 | Homepage: short commercial block — who for, what you fit, area, trust line, survey CTA (do not dilute ranking cost/guide posts) | High | Done 2026-11-12 (§9) |
| HC2 | `/our-blinds/` — real product paths, price guidance links, and when blinds beat shutters | High | Done 2026-11-19 (§9) |
| HC3 | `/news/` and `/recent-work/` indexes — stronger intros + distinctive card copy (not empty shells) | Medium | Done 2026-11-26 (§9) |
| HC4 | `/locations/` index — coverage summary and clear path into Leicester / Harborough / Derby pages | Medium | **Done 2026-12-03** — four coverage groups with a plain-English blurb each (Leicester and the city fringe; Loughborough, Charnwood and the Soar Valley; Melton Mowbray and Market Harborough; Derby and Derbyshire), all 14 location cards kept, a "what happens at a free home survey" block with links to the plantation and blinds cost guides. About 118 to 320 words. No title/meta/H1 change. |
| HC5 | `/about/` — named people, years trading, and two proof jobs (photos) | Medium | **Done 2026-12-10** — people and the 15-years-in-the-industry line were already on the page. Added the Loughborough tracked kitchen and the Houghton bedroom, with photos and links. Review counter aligned to 53 Google reviews (homepage counter too). Stats now render the real number in the HTML. No title/meta/H1 change. |
| HC6 | `/awnings/` — sentences under the six empty benefit headings, plus one proof job | Medium | **Done 2026-12-17** — two or three sentences on each card, from the model specs, the outdoor-living post and the Mountsorrel install. Sensors stay optional. No price section (none published). Mountsorrel photo and links added. No title/meta/H1 change. |

**Hold:** no title rewrites on style hubs, Leicester location, or blinds cost guide before their Monitor dates. Mark's three-post merge shipped 2026-11-19 (separate from HC1–HC5).

## Appendix E — AI visibility scorecard (December 2026 baseline)

Source: Share of Model report, 9 Dec 2026, 15 questions (6 local, 6 services, 3 buying), 45 answers. Scoring: Linked, Recommended, Mentioned, Not yet; a cited source with no company name does not count.

| Question | ChatGPT | Google AI | Copilot |
|----------|---------|-----------|---------|
| Leicester | Linked · 5th | Linked · 4th | Linked · 2nd |
| Loughborough | Linked · 1st | Linked · 1st | Linked · 1st |
| Derby | Not yet | Linked · 8th | Linked · 3rd |
| Market Harborough | Linked · 3rd | Linked · 4th | Linked · 2nd |
| Melton Mowbray | Linked · 1st | Linked · 2nd | Linked · 2nd |
| Leicestershire | Linked · 1st | Linked · 1st | Linked · 1st |
| Bay window shutters (Leicester) | Linked · 2nd | Linked · 3rd | Linked · 1st |
| Café-style shutters | Linked · 1st | Linked · 1st | Linked · 1st |
| French / bifold doors | Linked · 1st | Linked · 1st | Linked · 1st |
| Made-to-measure blinds (Leicester) | Not yet | Not yet | Not yet |
| Aluminium shutters | Linked · 3rd | Linked · 1st | Linked · 1st |
| Motorised blinds | Linked · 1st | Linked · 3rd | Linked · 2nd |
| Cost per window | Not yet | Not yet | Not yet |
| Shutters or blinds: worth it? | Not yet | Not yet | Not yet |
| Choosing a shutter company | Mentioned · 3rd | Not yet | Not yet |

Totals: 33 of 45 named; ChatGPT 11/15 (linked 10), Google AI 11/15, Copilot 11/15. Five answers cited the site without naming the company (Google: price, worth-it, choosing; Copilot: price, worth-it); if a cited chip counted, Google would be 14/15 and Copilot 13/15.
