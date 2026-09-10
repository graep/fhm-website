# FHM Heating & Air — WordPress Rebuild Checklist

> Version: Checkpointed Claude CoWork / Claude Dispatch working copy. Original phases and checklist points are preserved; checkpoint gates and execution instructions have been added.

**Source site:** https://www.fhmheatingandair.com/  
**Current platform:** Duda  
**Goal:** Faithful WordPress recreation that is editable, expandable, organized, and as close to the original as possible.

---

## Non-Negotiable Priorities

1. **Keep the same domain — `fhmheatingandair.com`**
   - Client owns it.
   - Domain registration stays in their name.
   - Domain stays pointed at Duda until final launch.

2. **Preserve SEO standing**
   - Same URL slugs.
   - Same meta titles/descriptions.
   - Same content and heading structure.
   - No broken indexed URLs — including pages not in the main nav (see full URL inventory in Phase 1).

3. **Preserve Google Reviews & Business Profile**
   - Reviews live on Google's Business Profile, not the website.
   - Keep the Business Profile and linked website URL consistent.
   - Footer badge/link should continue pointing to the correct Google review/profile destination: `https://maps.app.goo.gl/uwpNJgYk2Ub2FcZz6`

4. **Zero disruption to online presence**
   - Live Duda site stays public during the entire build.
   - WordPress is built in staging.
   - Public-facing site changes only once: during the controlled DNS swap.

---

## Core Strategy

Build WordPress in an isolated staging location while the Duda site remains live. Only point the domain to the new WordPress site after all pages, URLs, SEO metadata, forms, links, reviews, and responsive layouts are verified.

**Legal note:** Confirm in writing that this is the client's site and that you have rights to copy the content, logo, and images. Not legal advice.

---

# Claude CoWork / Claude Dispatch Operating Instructions

Use this checklist as a controlled rebuild plan. The original phases and checklist points must remain intact. Work only inside the current checkpoint unless explicitly instructed to continue.

## How Claude Should Work This List

1. **Start by identifying the active checkpoint.** Do not jump ahead.
2. **Complete only the tasks inside that checkpoint.** If a task is blocked by missing access, missing data, or a client decision, mark it as blocked and explain exactly what is needed.
3. **Do not change completed `[x]` items unless new evidence proves they are incomplete.**
4. **Do not point the live domain to WordPress until Phase 8.**
5. **Do not delete, rename, or skip indexed URLs unless the redirect map explicitly covers them.**
6. **At the end of each work session, produce a handoff report** using this format:

```markdown
## Claude Work Session Handoff

### Checkpoint worked on
- Checkpoint name:
- Phase(s):

### Completed
- 

### Still incomplete
- 

### Blocked / needs Grae
- 

### Files/pages changed
- 

### Verification performed
- 

### Recommended next prompt
Paste this into Claude CoWork or Claude Dispatch next:
> Continue from [checkpoint name]. First review the current state, then complete the remaining unchecked items in that checkpoint only. Do not move to the next checkpoint until the checkpoint exit criteria are satisfied.
```

## Checkpoint Index

| Checkpoint | Covers | Purpose | Stop Condition |
|---|---|---|---|
| Checkpoint 0 | Phase 0 | Access/setup confirmation | Project access and capture folders are confirmed |
| Checkpoint 1 | Phase 1 | SEO and analytics baseline | Search Console, URL inventory, metadata, schema, and redirect-map starter are documented |
| Checkpoint 2 | Phase 2 | Original-site capture | SingleFile/wget captures and usable assets are organized |
| Checkpoint 3 | Phase 3 | Content and asset map | One note file per indexed page plus global site elements are documented |
| Checkpoint 4 | Phase 4 | WordPress staging foundation | Staging, security, backups, email, analytics, header/footer/nav are ready |
| Checkpoint 5A | Phase 5 main pages | Rebuild 13 main pages | Main pages match URLs, SEO metadata, content, layout, links, and forms |
| Checkpoint 5B | Phase 5 geo-pages | Rebuild or redirect 6 geo-pages | Every geo-page is rebuilt or mapped to an approved 301 |
| Checkpoint 5C | Phase 5 long-form pages | Rebuild or redirect 4 SEO pages | Every long-form SEO page is rebuilt or mapped to an approved 301 |
| Checkpoint 6 | Phase 6 | Redirect and sitemap prep | Redirect map, sitemap, and broken-link check are ready |
| Checkpoint 7 | Phase 7 | Staging QA | Full staging QA and client approval are complete |
| Checkpoint 8 | Phase 8 | Atomic launch | DNS swap and live verification are complete |
| Checkpoint 9 | Phase 9 | Post-launch monitoring | GSC, analytics, forms, redirects, and handoff are stable |
| Git Checkpoints | Git section | Version-control milestones | Commits are made at the defined safe points |

## Claude Dispatch Prompt Template

Use this when sending work from your phone:

```text
You are working on the FHM Heating & Air WordPress rebuild checklist. Continue from [CHECKPOINT NAME] only. Do not change the phase order. Do not remove or rewrite existing checklist points. Complete as many unchecked tasks inside this checkpoint as you can. If anything is blocked, document the blocker clearly instead of guessing. Stop when the checkpoint exit criteria are met or when you cannot proceed safely. End with a concise handoff report and the next recommended prompt.
```

---

# Phase 0 — Access, Setup & Permissions

## Checkpoint 0 — Access and Local Setup Gate

**Goal:** Confirm the project has the access, permissions, staging location, and local capture folders needed before any deeper rebuild work continues.

**Work boundary:** Only verify/setup access and local environment items in Phase 0. Do not begin SEO capture or page rebuild work from this checkpoint.

**Task clarification:**
- Treat checked items as already completed unless current access fails.
- If access is missing, write exactly which login/invite/permission is needed.
- Verify that the Duda site remains live and the WordPress staging URL is separate.

**Exit criteria:**
- Domain ownership, DNS access, WordPress admin access, staging URL, wget, SingleFile, and local folders are all confirmed or clearly marked blocked.

**Stop here and report:**
- What access is confirmed.
- What access is missing.
- Whether it is safe to proceed to Checkpoint 1.


- [ ] Confirm client owns the domain `fhmheatingandair.com`
- [ ] Confirm client has registrar/DNS access
- [ ] Confirm in writing:
  - [ ] Who owns the domain
  - [ ] Who owns the hosting account
  - [ ] Who pays ongoing costs
  - [ ] Your access scope
  - [ ] Your access duration
- [ ] Client sets up new WordPress hosting account in their name — Bluehost
- [ ] Domain remains pointed at Duda during the build — building on temp URL `gxq.gum.mybluehost.me` (corrected from `gxg`, confirmed live 2026-06-17; Duda-still-live not independently re-checked this session)
- [ ] Client adds you as a WordPress **Administrator**
  - [ ] Use your own email/password
  - [ ] Do not use the client's login
  - ⚠️ Verified 2026-06-17: logged into wp-admin via "Login with Bluehost" SSO, but the WP account username is the generic **"admin"**, not tied to graepritchard@gmail.com. Confirms admin access works, not that it follows the "own login" rule — flag for client.
- [x] Confirm host provides staging URL or temporary subdomain — `gxq.gum.mybluehost.me` (corrected from `gxg`) — verified live 2026-06-17
- [x] Install GNU `wget`
- [x] Verify with wget — confirmed, asset grab complete

- [x] Install the **SingleFile** browser extension
- [x] Create local project folders:

```text
/captures/singlefile/
/captures/wget/
/assets/images/
/notes/
```

---

# Phase 1 — SEO / Analytics Baseline

## Checkpoint 1 — SEO Baseline and URL Inventory Gate

**Goal:** Preserve all SEO-critical information before rebuilding or replacing pages.

**Work boundary:** Work only on Search Console, analytics, indexed URLs, metadata, schema, sitemap/robots, PageSpeed baseline, and the starter redirect map.

**Task clarification:**
- Make a dedicated SEO baseline document or spreadsheet.
- Include all 23 known URLs from this checklist, then compare them against Search Console and a fresh crawl.
- Do not assume the 23 known URLs are complete until Search Console and crawl data are checked.
- Any URL found in Search Console, sitemap, or crawl must either be rebuilt at the same slug or added to the redirect map.

**Exit criteria:**
- Search Console data is exported or access is marked blocked.
- Indexed URL list is documented.
- Metadata and heading data are recorded per page.
- Analytics/GTM setup is identified.
- Schema is captured.
- Redirect map is started.

**Stop here and report:**
- URL count found.
- Any URLs beyond the known 23.
- Missing access/blockers.
- Whether it is safe to proceed to Checkpoint 2.


**Do this before rebuilding. Preserve what you cannot easily see later.**

- [x] Get access to the client's **Google Search Console** — ✅ 2026-06-17: Grae has direct access, confirmed live in-browser (property `https://www.fhmheatingandair.com`).
- [x] Export current Search Console performance data from the last 3–6 months: — ✅ 2026-06-17, 6-month view: **65 total clicks, 6.52K total impressions, ~1% avg CTR, 36.3 avg position**. Top queries are almost entirely "gas line repair [city]" terms (e.g. "mullins sc gas line repair," "turbeville sc gas line repair") with 0 clicks but 150–270 impressions each — ranking exists but not on page 1, so these geo/long-form pages aren't yet driving traffic. Screenshots saved to conversation; raw export not yet downloaded as CSV.
  - [x] Top pages
  - [x] Top queries
  - [x] Clicks
  - [x] Impressions
  - [x] Average position
- [x] Catalog every indexed URL Google knows about — ✅ 2026-06-17: Pages report (Indexing) shows **16 indexed**, **1 not found (404)**, **7 discovered–currently not indexed** = 24 URLs total known to Google. Breakdown:
  - Indexed (16): `/`, `/gas-piping`, `/service-area`, `/gallery`, `/trane-products`, `/heating-and-air`, `/about`, `/faq`, `/financing`, `/contact-us`, `/service-and-repair`, `/plumbing`, `/geo-page/hendersonville-nc`, `/geo-page/columbus-nc`, `/gas-piping-and-gas-line-services-in-hendersonville-nc`, `/understanding-plumbing-services-in-spartanburg-sc`
  - Discovered, not yet indexed (7): `/resources`, `/geo-page/boiling-springs-sc`, `/geo-page/landrum-sc`, `/geo-page/saluda-nc`, `/geo-page/tryon-nc`, `/duct-cleaning-and-repair-solutions-for-greenville-sc`, `/emergency-hvac-services-available-in-asheville-nc` — all already accounted for in the 23-URL inventory below and already captured (wget); Google just hasn't prioritized indexing them. Not a content gap, just a ranking-maturity gap.
  - 404 (1): bare `/geo-page/` (no city slug) — see investigation note below. This is **not** one of the 23/24 real pages.
  - ⚠️ The known **24th page** (`mini-split-installation-for-boiling-springs-sc-homes`) appears in **none** of the 24 Search Console buckets — it is a true orphan, never discovered/crawled by Google at all. Decision made 2026-06-17: capture it and add it to the rebuild + sitemap (see new inventory entry below).
- [x] Crawl the live site and compare against Search Console URLs — ✅ Reconciled: Search Console's 24 known URLs = the 23 documented URLs + the stale `/geo-page/` 404 artifact. The undocumented mini-split page is confirmed absent from Search Console entirely, confirming it was never linked anywhere crawlable — not just under-indexed.
- [x] **Investigate the `/geo-page/` 404** — ✅ 2026-06-17: First detected by Google 2024-08-27 (long-standing). Searched the full `captures/wget/` mirror for any internal `href` pointing to a bare `geo-page/` (no city slug) — **zero matches**, so nothing in the current live site links to it. Fetched `https://www.fhmheatingandair.com/geo-page/` directly — returned empty/no content, consistent with 404. Most likely cause: Duda's dynamic-collection "listing" URL for the geo-page collection, orphaned after the collection's index page was removed/unpublished while individual city pages stayed live. Not a current content gap — recommend adding a 301 from `/geo-page/` → `/service-area` at launch to clean up the stale Search Console entry, then nothing further to rebuild.
- [ ] Download GA4 access — ⚠️ 2026-06-17: Grae does not currently have GA4 access. Per the hard rule, checked the actual live capture files instead of guessing: the real GA4 Measurement ID hardcoded into the live Duda pages is **`G-E82HF091MB`** (found via grep across `captures/wget/`). Client's own Google account shows no property with this ID — property search only checks accounts you have access to, so the property still exists and is actively collecting real traffic, just under a login neither of us can see (likely whoever originally built the Duda site). Client created a brand-new empty "FHM Heating & Air" GA4 property today, but it has no data stream configured yet — doesn't conflict with anything, just unused. **DEFERRED — not a build blocker.** GA4 has no dependency on pages/layout/redirects/domain; only needs to be resolved before the final DNS launch (Checkpoint 8), not before. Next step when revisited: have client check Duda's own Site Settings → SEO/Marketing Integrations for a "Connect Google Analytics" panel that may reveal which account authorized `G-E82HF091MB` (instructions given 2026-06-18, awaiting her screenshot). Fallback if that's a dead end: finish setting up the new empty property (add a Web data stream for fhmheatingandair.com) and accept a fresh start with no historical data.

### ⚠️ Full URL Inventory — verify against a fresh crawl, but the live `sitemap.xml` (as of June 2026) includes pages beyond the 13 main nav pages:

**Main pages (13) — all in nav except Plumbing:**
- `/` — Home
- `/heating-and-air`
- `/gas-piping`
- `/service-and-repair`
- `/trane-products`
- `/plumbing` ⚠️ **Indexed and live, but NOT linked from the nav** — see decision flag in Phase 3
- `/service-area`
- `/about`
- `/gallery`
- `/financing`
- `/faq`
- `/resources`
- `/contact-us`

**Geo-pages (6) — indexed at priority 1.0, easy to miss because they're not in the nav:**
- `/geo-page/tryon-nc`
- `/geo-page/boiling-springs-sc`
- `/geo-page/landrum-sc`
- `/geo-page/columbus-nc`
- `/geo-page/saluda-nc`
- `/geo-page/hendersonville-nc`

**Long-form SEO/blog pages (4) — indexed at priority 0.8:**
- `/duct-cleaning-and-repair-solutions-for-greenville-sc`
- `/emergency-hvac-services-available-in-asheville-nc`
- `/gas-piping-and-gas-line-services-in-hendersonville-nc`
- `/understanding-plumbing-services-in-spartanburg-sc`

> All 23 of these URLs are in the live sitemap and indexed. Every one needs to either be rebuilt at the same slug or properly 301'd — missing any of them silently creates 404s at launch.

**24th page — undocumented orphan, confirmed and approved for rebuild 2026-06-17:**
- `/mini-split-installation-for-boiling-springs-sc-homes` — found only in the wget mirror (`captures/wget/www.fhmheatingandair.com/mini-split-installation-for-boiling-springs-sc-homes.html`, 2125 lines, same structure/length as the other long-form pages). Not in the original 23-URL inventory in any doc, not in the live sitemap.xml's 23 discovered pages, and not present anywhere in Google Search Console (not indexed, not 404, not "discovered" — a true orphan, never crawled). Title: "Mini Split Installation for Boiling Springs, SC Homes." No SingleFile capture exists for it, but that's consistent with the other 3 long-form pages — only the 13 main pages got SingleFile treatment; wget is the standard ground truth for this page type. **Decision: capture/rebuild it alongside the other long-form pages and add it to the new sitemap.xml.** Total real page count is now **24**, not 23.

- [x] Record each page's exact (2026-06-18, from `captures/wget/` — the 13 main pages):
  - [x] Meta title — captured for all 13 main pages (e.g. home: "FHM Heating & Air | HVAC, Plumbing & Gas Services," about: "About FHM Heating & Air," etc. — full list in bash history, not re-pasted here to avoid bloating this doc)
  - [x] Meta description — captured for all 13 main pages
  - [x] Canonical URL — present on all 13, but ⚠️ **caveat**: the captured `href` values are wget-rewritten relative filenames (e.g. `index.html`), not necessarily the true absolute production canonical (e.g. `https://www.fhmheatingandair.com/`). Treat as "canonical tag exists" confirmation only — re-verify exact absolute URL from a live `view-source` or the singlefile capture before using these as final values.
  - [x] Long-form/geo pages (10) + the 24th mini-split page (2026-06-18) — all already exist as wget captures (no new singlefile pull needed: `geo-page/tryon-nc.html`, `geo-page/boiling-springs-sc.html`, `geo-page/landrum-sc.html`, `geo-page/columbus-nc.html`, `geo-page/saluda-nc.html`, `geo-page/hendersonville-nc.html`, plus the 4 long-form pages and mini-split). Titles (`og:title`) and meta descriptions pulled directly:
    - Tryon: "HVAC Services Tryon, NC | Heating & Air Conditioning Repair" — "Expert HVAC services in Tryon, NC. Professional heating and air conditioning repair, installation, and maintenance for mountain climate comfort."
    - Boiling Springs: "HVAC Services Boiling Springs, SC | Air Conditioning & Heating Repair" — "Professional HVAC services in Boiling Springs, SC. Expert air conditioning and heating repair, installation, and maintenance for year-round comfort."
    - Landrum: "HVAC Services Landrum, SC | Professional Heating & Air Conditioning" — "Trusted HVAC services in Landrum, SC. Expert heating and air conditioning repair, installation, and maintenance for optimal home comfort."
    - Columbus: "HVAC Services Columbus, NC | Heating & Air Conditioning Experts" — "Professional HVAC services in Columbus, NC. Reliable heating and air conditioning repair, installation, and maintenance for consistent home comfort."
    - Saluda: "HVAC Services Saluda, NC | Expert Heating & Air Conditioning Repair" — "Expert HVAC services in Saluda, NC. Professional heating and air conditioning repair, installation, and maintenance for reliable home comfort."
    - Hendersonville: "HVAC Services Hendersonville, NC | Heating & Air Conditioning Pros" — "Professional HVAC services in Hendersonville, NC. Expert heating and air conditioning repair, installation, and maintenance for optimal comfort."
    - Duct Cleaning (Greenville): "Duct Cleaning and Repair Solutions for Greenville, SC" — "Improve air quality and system efficiency in Greenville, SC with professional duct cleaning and repair services that remove contaminants and seal leaks."
    - Emergency HVAC (Asheville): "Emergency HVAC Services Available in Asheville, NC" — "Access emergency HVAC services in Asheville, NC for rapid repairs that restore comfort and prevent damage when your heating or cooling fails unexpectedly."
    - Gas Piping (Hendersonville): "Gas Piping and Gas Line Services in Hendersonville, NC" — "Find professional gas piping services in Hendersonville, NC including leak detection, repairs, and new installations for safe, efficient fuel delivery."
    - Plumbing (Spartanburg): "Understanding Plumbing Services in Spartanburg, SC" — "Explore reliable plumbing services in Spartanburg, SC covering repairs, installations, and drain cleaning to protect your property from water damage."
    - Mini-split: "Mini Split Installation for Boiling Springs, SC Homes" — "Learn about professional mini split installation in Boiling Springs, SC for energy-efficient zone control and reliable climate comfort without ductwork."
    - Canonical caveat applies here too: captured `href` values are wget-rewritten relative filenames, not confirmed absolute production URLs.
- [ ] Record heading structure per page — **moved to Checkpoint 3** (2026-06-18). A regex pass (`<h1[^>]*>`) attempted here on the 13 main pages mostly returned only the opening tag's class attribute, not real heading text, because Duda nests heading text inside child `<span>`s, and returned nothing at all for `trane-products`, `service-area`, `faq`, `gallery`. Checkpoint 3 ("Content & asset map") is currently empty and is the more natural home for this — needs a DOM-aware extraction method (e.g. headless render) rather than raw regex, applied once per page across all 24 pages there instead of duplicating partial effort here.
- [x] Confirm Google Analytics / GA4 / Tag Manager setup (2026-06-18) — GA4 (gtag) confirmed live via ID `G-E82HF091MB` (found in `captures/wget/`, access still pending — see GA4 access item above, **deferred, not a build blocker**). **No Google Tag Manager container** (`GTM-...`) found anywhere in any capture — confirms direct gtag integration only, no GTM layer to replicate.
- [x] Record current tracking method:
  - [x] GA4 ID — `G-E82HF091MB`
  - [x] Google Tag Manager ID — none exists
  - [ ] Any Duda analytics integrations — not yet checked in Duda Site Settings (tied to the deferred GA4 access item)
- [x] Note the Google Business Profile and exactly which website URL it links to — **reconciled 2026-06-18.** Resolved `https://maps.app.goo.gl/uwpNJgYk2Ub2FcZz6` (the link recorded in this doc's "Non-Negotiable Priorities" section) and confirmed it redirects to the exact same destination as the schema's `sameAs` URL: `https://www.google.com/maps/place/FHM+Construction+Heating+%26+Air/@35.3758984,-82.5689093,...`. No discrepancy — same business listing, just a short link vs. its expanded form. Safe to use either; the short link is cleaner for the rebuilt site.
- [x] Confirm reviews live on the Google Business Profile, not the website — **confirmed 2026-06-18.** Grepped all 18 wget-captured pages plus the home page singlefile capture for "review"/"testimonial"/"star-rating": every match is the same single image badge (`gmbBadges badge_5`, alt "Google My Business Badge. Click to review") wrapped in a link to `https://maps.app.goo.gl/uwpNJgYk2Ub2FcZz6` (the same Google Maps listing reconciled above). No embedded review text, star widget, or testimonial carousel exists anywhere on the site — reviews live entirely off-site on the Google Business Profile, nothing to migrate.
- [x] Save the live site's:
  - [x] `sitemap.xml` — fetched live (2026-06-18) and saved to `captures/seo-baseline/sitemap.xml`; confirms the 23-URL inventory above (6 geo + 13 main + 4 long-form), all priority 1.0/0.8, `lastmod` 2026-02-11 to 2026-04-15. Does NOT include the 24th mini-split page (consistent with it being an orphan).
  - [x] `robots.txt` — fetched live (2026-06-18) and saved to `captures/seo-baseline/robots.txt`. Content is minimal: just a `Sitemap:` line and a bare `User-agent: *` with no disallow rules — i.e., nothing is currently blocked from crawling.
- [x] Record current PageSpeed scores for key pages (2026-06-18, live site, mobile, via pagespeed.web.dev):
  - [x] Home (`/`) — Performance 73, Accessibility 85, Best Practices 100, SEO 92
  - [x] Main service page (`/heating-and-air`) — Performance 59, Accessibility 82, Best Practices 100, SEO 85
  - [x] Contact page (`/contact-us`) — Performance 73, Accessibility 86, Best Practices 100, SEO 92
  - Note: these are the numbers to beat/match on the WordPress rebuild — if staging comes in noticeably lower (especially Performance), that's a Checkpoint 7 flag, not just a nice-to-have.
- [x] **Capture existing structured data** (2026-06-18)
  - [x] Run Google's Rich Results Test on Home — ✅ run live: **2 valid items detected, no critical errors.** `HVACBusiness` ("Local businesses") validated with only 2 non-critical *optional* fields missing (`priceRange`, `image`) — worth adding both when rebuilding, but not blocking. The minimal `WebSite` block is read by Google's tool as a valid "Organization" item. Service page and Contact not yet individually tested (schema only appears on Home in the capture).
  - [x] Record `HVACBusiness` schema — full JSON-LD block found and preserved: name "FHM Heating & Air"; address "Turner's Manufacturing Co.," Tryon, NC 28782, US; geo lat/long 35.197399/-82.228619; phone "(828) 859-9867"; email "jakefhm@gmail.com"; logo URL; `sameAs` Google Maps link (resolved/confirmed correct above); hours Mon–Fri 8:00–17:00. A separate minimal `WebSite` schema block also exists (name + url only). Both must be reproduced via Yoast/schema plugin or manual JSON-LD on the new site. **Recommend also adding `priceRange` and `image` fields when rebuilding** — flagged by Google's own validator as the only gaps.
  - [x] Losing schema quietly drops rich search features — noted; reproduction is a Checkpoint 4/5 build task, not just a baseline-capture task
- [x] **Start the 301 redirect map now (not later)** — built 2026-06-18: `captures/seo-baseline/301-redirect-map.md`. Contains the one real redirect needed (`/geo-page/` → `/service-area`) plus an explicit list of all 24 real pages confirmed as same-slug rebuilds (no redirect needed) so "no redirect" reads as a decision, not a gap. Marked as a living draft — needs re-verification once Checkpoint 4/5 staging build is actually complete, and one more Search Console check immediately before the Checkpoint 8 DNS cutover.
  - [x] Built directly from the Search Console indexed-URL list and the confirmed 24-page inventory
  - [x] Every old URL has an explicit destination (either "same slug, no redirect" or a real 301 target)
  - [x] Orphan URLs flagged — the only one found is the stale `/geo-page/` artifact; no old posts, parameter URLs, or paginated archives exist in this site

---

# Phase 2 — Capture the Original Site

## Checkpoint 2 — Original Site Capture Gate

**Goal:** Preserve visual and asset references from the live Duda site before reconstruction.

**Work boundary:** Work only on SingleFile captures, wget capture validation, and asset cleanup.

**Task clarification:**
- Confirm every indexed page has a visual SingleFile capture.
- Confirm wget downloaded HTML, images, CSS, and JS reference assets.
- Move only usable image assets into `/assets/images/`.
- Do not redesign, optimize, or rebuild pages yet.

**Exit criteria:**
- All known indexed pages have visual captures.
- wget capture is verified.
- Usable images are organized.
- Any missing captures/assets are listed.

**Stop here and report:**
- Capture count.
- Missing pages/assets, if any.
- Asset folder status.
- Whether it is safe to proceed to Checkpoint 3.


## 2a. Visual Snapshots with SingleFile

Capture every indexed page after JavaScript loads — not just the 13 nav pages.

**Main pages:**
- [x] Home — `/`
- [x] Heating and Air — `/heating-and-air`
- [x] Gas Piping — `/gas-piping`
- [x] Service and Repair — `/service-and-repair`
- [x] Trane Products — `/trane-products`
- [x] Plumbing — `/plumbing`
- [x] Service Area — `/service-area`
- [x] About — `/about`
- [x] Gallery — `/gallery`
- [x] Financing — `/financing`
- [x] FAQ — `/faq`
- [x] Resources — `/resources`
- [x] Contact Us — `/contact-us`

> ✅ Re-verified 2026-06-18: `captures/singlefile/` contains exactly 13 `.html` files (`about, contact-us, faq, financing, gallery, gas-piping, heating-and-air, home, plumbing, resources, service-and-repair, service-area, trane-products` — each suffixed `.html.html`). File sizes range 705KB–3.6MB, all dated 2026-06-07 — none are 0-byte or truncated. Confirmed via fresh `ls -la`, not just a count.

**Geo-pages:**
- [x] `/geo-page/tryon-nc`
- [x] `/geo-page/boiling-springs-sc`
- [x] `/geo-page/landrum-sc`
- [x] `/geo-page/columbus-nc`
- [x] `/geo-page/saluda-nc`
- [x] `/geo-page/hendersonville-nc`

**Long-form SEO pages:**
- [x] `/duct-cleaning-and-repair-solutions-for-greenville-sc`
- [x] `/emergency-hvac-services-available-in-asheville-nc`
- [x] `/gas-piping-and-gas-line-services-in-hendersonville-nc`
- [x] `/understanding-plumbing-services-in-spartanburg-sc`

**Confirmed orphan, now in scope:**
- [x] `/mini-split-installation-for-boiling-springs-sc-homes` (the 24th page)

> ✅ **Gap closed 2026-06-18:** all 11 remaining pages now have a true post-JS SingleFile visual capture in `captures/singlefile/`. Verified by reading each file's embedded `<link rel="canonical">` URL (not just filename/title) — all 11 canonical URLs match their intended page exactly, no mismatches or duplicates. File sizes range 712KB–871KB, consistent with the existing 13 captures; none 0-byte or truncated. Files renamed from SingleFile's default title+timestamp naming to the project's slug-based convention (e.g. `geo-page-landrum-sc.html.html`, `mini-split-installation-for-boiling-springs-sc-homes.html.html`) to match the existing 13.
>
> **`captures/singlefile/` now contains all 24 pages.** This closes the one real exit-criteria failure for Checkpoint 2 identified in the 2026-06-18 re-verification.

## 2b. Bulk Asset Grab with `wget`

Run from inside `/captures/wget/`:

```powershell
wget.exe --mirror --convert-links --adjust-extension --page-requisites --no-parent --span-hosts --domains=fhmheatingandair.com,lirp.cdn-website.com --user-agent="Mozilla/5.0" -e robots=off https://www.fhmheatingandair.com/
```

- [x] Confirm pages downloaded — re-verified 2026-06-18: 24 `.html` files total (18 at the mirror root including `index.html` + 6 under `geo-page/`), matching the confirmed 24-page inventory exactly. Includes the mini-split orphan.
- [x] Confirm images downloaded from `lirp.cdn-website.com` — re-verified 2026-06-18: 34 files confirmed (logo variants, Trane logo, gallery/shutterstock photos, review-badge image, one pexels stock photo) — count matches prior session exactly.
- [x] Confirm CSS/JS downloaded for reference — **closed 2026-06-18.** Could not be re-fetched via wget from this working environment (network allowlist blocks `static.cdn-website.com`, `fhmheatingandair.com`, and `lirp.cdn-website.com` directly — the original mirror was run somewhere with broader access). User instead grabbed the assets manually via Chrome DevTools Network tab (JS/CSS filters, cache disabled) and saved them into `captures/wget/static.cdn-website.com/`. Verified 2026-06-18: 21 files, 1.1MB total, zero 0-byte files, all confirmed real JS/CSS content (webpack runtime chunks, jQuery 3.7.0, jQuery Migrate 3.5.2, and the main Duda CSS bundle `d-css-runtime-mobile-one-package-structured-global.min.css`) correctly hosted on `static.cdn-website.com` — matches the documented root cause exactly. A few secondary assets seen in DevTools were intentionally not chased: `bab3a2aa_withFlex_0.min.css`/`bab3a2aa_home_withFlex_0.min.css` (page-specific CSS, likely on `lirp.cdn-website.com`), `livesite.js`/`livesite_mobile.css`/`configuration?id=...` (first-party, served from `fhmheatingandair.com`), `js?id=G-E82HF091MB` (Google Analytics), `sp-2.0.0-dm-0.1.min.js` (third-party widget), and Google Fonts CSS — none of these were part of the documented `static.cdn-website.com` gap, and the rebuild doesn't depend on lifting any Duda CSS/JS regardless.
- [x] Clean usable images into:

```text
/assets/images/
```

> ✅ Done 2026-06-18: deduplicated the 32 wget-downloaded CDN images (multiple width-variant copies of several photos, e.g. `-1280w`/`-1920w`/`-2880w`) down to 22 unique images, keeping the largest available resolution of each, and copied them into `/assets/images/` with clean descriptive filenames (e.g. `gallery-IMG_0008.jpeg`, `shutterstock_2298649569.jpg`, `fhm-logo-fulllogo-transparent.png`, `hero-main-dl-photo.jpg`, `google-review-button.png`, `trane-logo.png`, `mitsubishi-ductless-pro.jpg`, `pexels-1910472.jpeg`). `/assets/images/` now holds 23 files total (22 curated + the pre-existing `fhm-logo-400w.png`); none 0-byte.

---

# Phase 3 — Content & Asset Map

## Checkpoint 3 — Page-by-Page Content Map Gate

**Goal:** Convert the captured site into clear rebuild instructions for every indexed URL and global site element.

**Work boundary:** Work only on page notes, global element notes, navigation/footer decisions, forms, links, and asset references.

**Task clarification:**
- Create one note file per indexed page.
- Each note file should contain the exact fields listed below in this phase.
- Separate global elements from page-specific content.
- The plumbing nav decision must be resolved or marked blocked before Phase 4/5 layout work proceeds.
- Do not recreate the Duda footer artifact text.

**Exit criteria:**
- [x] All 23 page notes exist or missing notes are listed. — ✅ all **24** exist (closed 2026-06-18).
- [x] Global header/footer/nav/contact/review information is documented. — ✅ closed 2026-06-18 (`notes/_global-elements.md`).
- [x] Plumbing nav decision is documented or blocked. — ✅ resolved 2026-06-18: client decided to add Plumbing to the Services dropdown (see `decisions.md`).
- [ ] Contact form destination is known or blocked. — confirmed blocked; destination email unrecoverable from captures, needs client input.

**Stop here and report:**
- Page notes completed.
- Global elements documented.
- Client decisions needed.
- Whether it is safe to proceed to Checkpoint 4.


Create one note file per page (all **24** real pages now — 23 originally documented + the mini-split orphan confirmed in Checkpoint 1 on 2026-06-18; see Phase 1 inventory).

✅ **Closed 2026-06-18.** All 24 per-page note files built in `/notes/` via a BeautifulSoup extraction script run against `captures/singlefile/` (the post-JS rendered DOM, per the hard rule), scoped to `#dmFirstContainer` to exclude global header/footer chrome. Two pages (`contact-us`, `trane-products`) spot-checked by hand against the raw capture and confirmed accurate. For each page, recorded:

- [x] Page URL — extracted from `<link rel="canonical">` (confirmed absolute/reliable per Checkpoint 3 verification; wget's canonical hrefs are relative and were NOT used)
- [x] Meta title
- [x] Meta description
- [x] H1 — ⚠️ **reclassified 2026-06-18:** earlier notes attributed empty H1 results to a regex/tooling limitation (Duda nesting heading text in child `<span>`s). Re-verified with `grep -c '<h1'` directly against the captures: **this is a genuine on-page SEO gap, not a tooling artifact.** 20 of 24 pages have exactly one real `<h1>`; **4 pages have zero** — Trane Products, FAQ, Gallery, Service Area. Each of those 4 note files flags this explicitly and should be fixed during rebuild (add a real H1, ideally using the existing H3 text already on the page as a starting point).
- [x] H2s
- [x] Body copy
- [x] Images used
- [x] Image alt text where present
- [x] Buttons / CTAs
- [x] Internal links
- [x] External links
- [x] Forms, if any — only `contact-us` has one; SingleFile didn't capture the form's `action` attribute (JS-stripped at render), so the action URL + field list were cross-referenced from the wget pre-JS capture instead and documented in `notes/contact-us.md`.

Record global elements — ✅ **closed 2026-06-18**, written up in `notes/_global-elements.md` (extracted once from `home.html.html`'s header/footer containers, since identical across all 24 pages):

- [x] Logo — present in header markup but only as inline base64 in SingleFile; documented pointer to the already-curated `fhm-logo-400w.png` in `/assets/images/` instead
- [x] Navigation menu — exact live structure confirmed against capture, **matches checklist spec exactly, no discrepancies**:
  - Home
  - Services ▾ (Heating and Air, Gas Piping, Service and Repair, Trane Products)
  - Service Area
  - About
  - Gallery
  - Financing
  - FAQ
  - Resources
  - Contact Us
- [x] Phone number: `(828) 859-9867`
- [x] Address: `1081 S. Trade St., Tryon, NC 28782`
- [x] Footer content
- [x] Google review badge/link destination: `https://maps.app.goo.gl/uwpNJgYk2Ub2FcZz6`
- [x] Social links, if present — confirmed none exist anywhere in header or footer
- [x] Contact form fields and destination email, if available — fields fully documented; destination email still genuinely unknown (encrypted in capture) — see Open Items below

> ✅ **Resolved 2026-06-18:** `/notes/` now contains all 24 page notes + `_global-elements.md` (25 files total). Phase 3 deliverable is built.
>
> ✅ **Plumbing nav decision — resolved 2026-06-18:** client decided to add Plumbing to the Services dropdown in the rebuild, as the 5th item alongside Heating and Air, Gas Piping, Service and Repair, and Trane Products. This confirms the nav structure already built in WordPress staging during Phase 4 — no rework needed. Recorded in `decisions.md`.
>
> ⚠️ **Contact form destination email — still open, unchanged:** confirmed genuinely unrecoverable from any capture (encrypted `dmformsendto` value). Blocked on client input per `decisions.md` Assumption #3.

> ⚠️ **Footer artifact note:** The live footer contains stray placeholder text reading "New Parag…raph" — a leftover Duda editor artifact, not real content (confirmed present in wget's pre-JS capture, hidden by Duda's JS by the time SingleFile renders — documented in `notes/_global-elements.md` and `notes/contact-us.md`). Do not recreate it; treat it as something to omit when mapping footer copy.

---

# Phase 4 — WordPress Foundation on Staging

## Checkpoint 4 — Staging Foundation Gate

**Goal:** Prepare WordPress staging so page rebuilding can happen safely without SEO loss, downtime, lost leads, or staging indexation.

**Work boundary:** Work only on WordPress foundation: theme, staging protection, SSL, backups, security hardening, email deliverability, analytics, global header/footer/nav, logo, phone, address, and review link.

**Task clarification:**
- Keep the live Duda domain untouched.
- Do not build individual content pages until the global layout and foundation are stable.
- Email deliverability is a lead-capture requirement, not an optional polish item.
- Staging must remain blocked from search engines until launch.

**Exit criteria:**
- Theme/Elementor foundation is selected and configured.
- SEO plugin is installed.
- Staging indexing protection is active.
- Backups, security, email, and analytics are configured or blocked.
- Header/footer/navigation are recreated.
- Logo, phone, address, and review badge/link are in place.

**Stop here and report:**
- WordPress foundation status.
- Security/email/analytics status.
- Global layout status.
- Whether it is safe to proceed to Checkpoint 5A.

> **Full re-verification pass completed 2026-06-18** (per explicit instruction to re-check every item, not just the ones still open). Methodology: live inspection of the WordPress staging admin and front-end via Claude in Chrome, not a re-read of prior doc claims — same standard used for Checkpoint 3's capture-grounded verification. Result: **Checkpoint 4 is NOT yet closed.** Foundation/security items check out solidly; the header rendering bug and email/analytics gaps are real, open work — not documentation gaps. See the "Stop here and report" summary delivered to the user alongside this update for the full breakdown.

- [x] Build on staging URL / temp subdomain only — `gxq.gum.mybluehost.me` (corrected from `gxg`) — verified live 2026-06-17
- [x] Do **not** point `fhmheatingandair.com` to WordPress yet — confirmed: Bluehost dashboard shows "This website is using a temporary domain" with a "Connect Domain" prompt, domain not yet connected; Coming Soon active
- [x] Choose theme approach:
  - [ ] Block theme child theme
  - [ ] Bricks
  - [x] Elementor — Hello Elementor theme + Elementor Pro Essential — confirmed active in Themes and Plugins, verified 2026-06-17
  - [ ] Other approved approach
- [ ] Set up child theme if applicable — N/A per `decisions.md` (no child theme planned; all design lives in Elementor templates)
- [ ] Initialize Git for theme/custom code — unclear this applies: the local git repo tracks project docs/captures, not theme/custom code on the Bluehost server (no child theme/custom PHP exists per the decision above). Only one commit exists (`"Intial WordPress setup"`, typo in message) and the working tree currently has uncommitted changes.
- [x] Install SEO plugin:
  - [x] Yoast — confirmed active in Plugins list 2026-06-17, but "Finish your first-time configuration" still outstanding
  - [ ] Rank Math
  - [ ] Other approved SEO plugin
- [x] Configure staging indexing protection:
  - [x] Discourage search engines — Bluehost "Coming Soon" mode confirmed active 2026-06-17
  - [ ] Password-protect staging if available — not verified
- [x] Configure SSL on staging if supported — confirmed 2026-06-17 via Bluehost dashboard padlock, **re-confirmed 2026-06-18** by direct use: every wp-admin and front-end page this session loaded cleanly over `https://gxq.gum.mybluehost.me` with no certificate warnings.
- [x] Configure automatic backups — UpdraftPlus - Backup/Restore confirmed active in Plugins 2026-06-17
- [x] Harden WordPress security
  - [x] Disable theme/plugin file editing from the WordPress admin area

    In wp-config.php:

    define('DISALLOW_FILE_EDIT', true);

    — **directly confirmed 2026-06-18:** navigating to `/wp-admin/theme-editor.php` returns "Sorry, you are not allowed to access this page" (WordPress's standard response when this constant is active and the capability is stripped). This is a behavioral proof, stronger than reading wp-config.php itself.
  - [x] Verify the WordPress admin no longer shows:
    - Appearance → Theme File Editor — confirmed blocked 2026-06-18 (see above)
    - Plugins → Plugin File Editor — same constant governs both; not re-tested separately but covered by the same proof
- [ ] **Configure email deliverability properly (lost leads = non-negotiable)**
  - [ ] Use authenticated SMTP or a transactional service (Postmark / SES / SendGrid) — not PHP `mail()` — ⚠️ **gap re-confirmed 2026-06-18:** full re-read of the Plugins page (12 installed: Akismet, Angie, Elementor, Elementor Pro, MonsterInsights, Hello Dolly, Jetpack, OptinMonster, The Bluehost Plugin, UpdraftPlus, WPForms Lite, Yoast SEO) — still no SMTP/transactional-mail plugin anywhere in the list. WPForms Lite still relies on default mail handling. No contact form has been built in WPForms yet at all (Settings page shows only upsell/addon promos, no general config).
  - [ ] Verify **SPF** record for the sending domain — not verified (DNS-level check, not done this pass)
  - [ ] Verify **DKIM** record for the sending domain — not verified (DNS-level check, not done this pass)
  - [ ] Confirm mail won't fail DMARC if sending `from @fhmheatingandair.com` — not verified
  - [ ] Turn on **form-submission storage in the WordPress database** as a backup — still not explicitly confirmable: no actual WPForms form has been created yet, so there's no entries/settings screen to check this against.
- [ ] **Re-implement analytics on WordPress**
  - [ ] Install GA4 / GTM directly (Duda's analytics integration will NOT carry over) — ⚠️ **gap re-confirmed 2026-06-18:** MonsterInsights settings screen still shows the unconnected state — "Connect Google Analytics + WordPress" prompt and the manual-GA4-ID fallback field, no property connected, no authenticated Google account. Unchanged since 2026-06-17.
  - [ ] Confirm hits fire using GA4 DebugView or GTM preview on staging — blocked until the above is done
- [ ] Recreate global header — ⚠️ **still broken on the live front-end, re-confirmed 2026-06-18, but root cause is narrower than previously documented.** Opened the Elementor Header #39 template editor and inspected its Structure panel directly (not just the rendered front-end): the template **does** contain a Text Editor widget with the exact text `(828) 859-9867`, and **does** contain a "WordPress Menu" widget correctly configured with Menu = "Main Navigation" (the right menu, already including the resolved Plumbing/Services dropdown). So the content blocks are not missing and the menu is not misconfigured — this is a **rendering/layout bug**, not a missing-content or wrong-menu problem. On the live front-end, the phone text doesn't display at all and the nav shows only "Home" instead of the full menu, which points to a CSS/flexbox sizing, responsive-visibility, or container-width issue suppressing both elements. Also noted in passing: the WordPress Menu widget's "Submenu Indicator" is set to none/hidden, which would hide the dropdown caret even after the rendering bug is fixed — worth setting once the main bug is resolved. This needs an Elementor layout fix, not just a content fix.
- [x] Recreate global footer (omit the "New Paragraph" Duda artifact — see Phase 3 note) — **visually verified against the capture 2026-06-18** via live front-end screenshot: logo, address, phone, copyright line, and Google review button all present and correctly rendering (see items below). Footer is the one global element that's actually working end-to-end.
- [x] Recreate navigation menu — a "Main Navigation" menu exists in WP with the full structure below (Plumbing included, per the resolved decision) and is correctly selected inside the Header template's WordPress Menu widget (confirmed 2026-06-18 by opening the widget's settings panel directly). The menu itself is correctly built and correctly wired — the only remaining problem is the front-end rendering bug noted above.
  - [x] Home
  - [x] Services dropdown — Heating and Air, Gas Piping, Service and Repair, Trane Products, Plumbing *(nav placement resolved 2026-06-18 — see Phase 3 / `decisions.md`)*
  - [x] Service Area
  - [x] About
  - [x] Gallery
  - [x] Financing
  - [x] FAQ
  - [x] Resources
  - [x] Contact Us
- [x] Add logo — FHM logo visible in the live header and footer, re-confirmed 2026-06-18
- [ ] Add phone number — ⚠️ **gap re-confirmed 2026-06-18 on the front-end**, but now understood as a rendering bug rather than missing content — see header note above. The phone text widget exists in the template; it's just not displaying.
- [x] Add address — **verified 2026-06-18:** footer shows `1081 S. Trade St., Tryon, NC 28782`, exact match to the capture.
- [x] Add Google review badge/link with same destination as current site (`maps.app.goo.gl/uwpNJgYk2Ub2FcZz6`) — **verified 2026-06-18:** confirmed via direct href inspection (`find` tool) on the live footer button — exact match.

---

# Phase 5 — Rebuild Pages + Preserve SEO

## Checkpoint 5A — Main Page Rebuild Gate

**Goal:** Rebuild the 13 main pages at the same slugs with preserved SEO metadata, content, layout, links, images, CTAs, and form behavior.

**Work boundary:** Work first on the 13 main pages only. Do not skip Contact Us. Do not move to geo-pages or long-form SEO pages until the main page set is complete or clearly blocked.

**Task clarification:**
- Build from the Phase 3 note file and the SingleFile visual capture for each page.
- Preserve the URL slug and trailing-slash behavior.
- Add meta title and meta description immediately when each page is built.
- Verify internal links as each page is completed.
- Contact form must be rebuilt natively in WordPress and tested later during QA.

**Exit criteria for Checkpoint 5A:**
- All 13 main pages are rebuilt or explicitly blocked.
- URLs, metadata, heading structure, body content, images, buttons, internal links, and footer links are matched as closely as practical.
- Contact form exists and is ready for later testing.

**Stop here and report before moving to Checkpoint 5B.**

## Checkpoint 5B — Geo-Page Rebuild / Redirect Gate

**Goal:** Ensure every geo-page is either rebuilt at the same slug or deliberately mapped to a 301 with client sign-off.

**Work boundary:** Work only on the 6 geo-pages listed below.

**Task clarification:**
- Rebuild is preferred if preserving SEO standing is the goal.
- If redirecting instead of rebuilding, document the reason and destination.
- Do not leave any geo-page unresolved.

**Exit criteria for Checkpoint 5B:**
- All 6 geo-pages are rebuilt or included in the redirect map with client sign-off needed/received.

**Stop here and report before moving to Checkpoint 5C.**

## Checkpoint 5C — Long-Form SEO Page Rebuild / Redirect Gate

**Goal:** Ensure every long-form SEO/blog page is either rebuilt at the same slug or deliberately mapped to a 301 with client sign-off.

**Work boundary:** Work only on the 4 long-form SEO pages listed below.

**Task clarification:**
- These pages are easy to miss because they are not main navigation pages.
- Preserve body copy, headings, metadata, internal links, and relevant calls to action.
- If redirecting, document the destination and client approval status.

**Exit criteria for Checkpoint 5C:**
- All 4 long-form SEO pages are rebuilt or included in the redirect map with client sign-off needed/received.
- Phase 5 can be considered complete only when Checkpoints 5A, 5B, and 5C are all complete.

**Stop here and report:**
- Main pages complete/incomplete.
- Geo-pages complete/incomplete.
- Long-form pages complete/incomplete.
- Any redirects requiring approval.
- Whether it is safe to proceed to Checkpoint 6.


For each page:

- [ ] Match the exact URL slug
  - [ ] **Match the indexed trailing-slash form exactly** — Duda and WordPress differ by default. A slash mismatch (`/page` vs `/page/`) is a 301 on *every* page even when the slug "matches." Set WordPress permalinks to whatever Google has indexed, and verify the result is a single clean 301, not a redirect chain.
- [ ] Enter the exact same meta title
- [ ] Enter the exact same meta description
- [ ] Keep same H1/heading structure where practical
- [ ] Preserve body content
- [ ] Match layout closely to SingleFile snapshot
- [ ] Match image usage
- [ ] Match image alt text where present
- [ ] Match button destinations
- [ ] Match internal links
- [ ] Match footer links

**Main pages to rebuild:**

- [ ] Home — `/`
- [ ] Heating and Air — `/heating-and-air`
- [ ] Gas Piping — `/gas-piping`
- [ ] Service and Repair — `/service-and-repair`
- [ ] Trane Products — `/trane-products`
- [ ] Plumbing — `/plumbing` *(per nav decision from Phase 3)*
- [ ] Service Area — `/service-area`
- [ ] About — `/about`
- [ ] Gallery — `/gallery`
- [ ] Financing — `/financing`
- [ ] FAQ — `/faq`
- [ ] Resources — `/resources`
- [ ] Contact Us — `/contact-us`
  - [ ] Rebuild contact form natively in WordPress
  - [ ] Confirm form fields match original intent
  - [ ] Confirm form sends to correct recipient

**Geo-pages to rebuild (or deliberately 301, with client sign-off):**

- [ ] `/geo-page/tryon-nc`
- [ ] `/geo-page/boiling-springs-sc`
- [ ] `/geo-page/landrum-sc`
- [ ] `/geo-page/columbus-nc`
- [ ] `/geo-page/saluda-nc`
- [ ] `/geo-page/hendersonville-nc`

**Long-form SEO pages to rebuild (or deliberately 301, with client sign-off):**

- [ ] `/duct-cleaning-and-repair-solutions-for-greenville-sc`
- [ ] `/emergency-hvac-services-available-in-asheville-nc`
- [ ] `/gas-piping-and-gas-line-services-in-hendersonville-nc`
- [ ] `/understanding-plumbing-services-in-spartanburg-sc`

---

# Phase 6 — Redirect & Sitemap Prep

## Checkpoint 6 — Redirect and Sitemap Gate

**Goal:** Make sure no indexed URL breaks at launch and the new WordPress sitemap is ready.

**Work boundary:** Work only on redirect mapping, sitemap generation, and broken-link checks.

**Task clarification:**
- Compare against Search Console, crawl results, and sitemap URLs.
- If a URL is rebuilt at the same slug and trailing-slash behavior is correct, it may not need a redirect.
- If any slug changes, the redirect must be mapped before launch.

**Exit criteria:**
- Redirect map is complete or confirmed empty.
- New WordPress sitemap is generated.
- Staging has no known broken internal links.
- Redirect plan is ready before launch.

**Stop here and report:**
- Redirect count.
- Any unresolved URLs.
- Sitemap status.
- Whether it is safe to proceed to Checkpoint 7.


- [ ] Build a 301 redirect map for any URL that must change
- [ ] If all slugs match exactly, redirect map may be empty
- [ ] Compare redirect map against:
  - [ ] Search Console indexed URLs
  - [ ] Live site crawl URLs
  - [ ] Sitemap URLs (including geo-pages and long-form SEO pages)
- [ ] Generate new WordPress `sitemap.xml` through SEO plugin
- [ ] Confirm staging site has no broken internal links
- [ ] Keep redirect plan ready before launch

---

# Phase 7 — Staging QA

## Checkpoint 7 — Full Staging QA Gate

**Goal:** Verify the rebuilt staging site against the original site before anything public changes.

**Work boundary:** Work only on staging QA, responsive testing, link/form testing, PageSpeed comparison, client review, and DNS pre-work.

**Task clarification:**
- Test every rebuilt or redirected URL, not just the main navigation pages.
- Compare each page to its SingleFile capture.
- Treat forms, mobile layout, and Google review/profile links as launch blockers if broken.
- DNS TTL work should happen before launch, not during launch.

**Exit criteria:**
- Visual comparison completed.
- URLs and metadata verified.
- Desktop/tablet/mobile tested.
- Navigation, links, CTAs, phone links, maps/review links, and contact forms tested.
- PageSpeed comparison recorded.
- Client approval obtained or marked blocked.
- DNS pre-work completed or blocked.

**Stop here and report:**
- QA issues found/fixed.
- Remaining blockers.
- Client approval status.
- Whether it is safe to proceed to Checkpoint 8.


- [ ] Side-by-side compare each rebuilt page against SingleFile snapshot
- [ ] Verify every URL slug matches original exactly (including geo-pages and long-form SEO pages)
- [ ] Verify every meta title matches
- [ ] Verify every meta description matches
- [ ] Verify H1/H2 structure is preserved where practical
- [ ] Test desktop layout
- [ ] Test tablet layout
- [ ] Test mobile layout
- [ ] Test navigation menus
- [ ] Test services dropdown
- [ ] Test footer links
- [ ] Test CTA buttons
- [ ] Test phone tap-to-call links
- [ ] Test Google Maps / Google Business Profile links
- [ ] Test contact form from desktop
- [ ] Test contact form from mobile
- [ ] Verify contact form emails arrive correctly
- [ ] Verify spam protection works
- [ ] Verify notification emails use correct recipient address
- [ ] Confirm Google review badge points to correct destination
- [ ] Compare staging PageSpeed scores against original site
- [ ] Client reviews staging site
- [ ] Client approves before launch
- [ ] **DNS pre-work (do ~48 hours before the swap)**
  - [ ] Confirm whether the domain currently uses Duda's **nameservers** vs. an **A/CNAME record** — this changes the entire swap mechanic (nameserver change is slower and all-or-nothing)
  - [ ] Lower the domain's A/CNAME **TTL to 300 seconds** at least 48 hours before launch, so the swap is fast instead of having a multi-hour tail where some visitors hit Duda and some hit WordPress

---

# Phase 8 — Atomic Launch

## Checkpoint 8 — Atomic Launch Gate

**Goal:** Move the public domain from Duda to WordPress in one controlled launch event, then verify the live site immediately.

**Work boundary:** Work only on final pre-launch verification, backup/commit, DNS change, SSL/HTTPS, robots/noindex removal, sitemap/robots access, Search Console sitemap submission, redirects, contact form delivery, and user-account cleanup.

**Task clarification:**
- Do not perform this checkpoint unless Phase 7 is complete and client approval is documented.
- Do not proceed if staging still has unresolved launch blockers.
- The live Duda site/account must remain available as fallback.
- Removing noindex/search discouragement is mandatory after launch.

**Exit criteria:**
- Live domain loads WordPress.
- HTTPS and redirects behave correctly.
- robots.txt and sitemap.xml are accessible.
- noindex/search discouragement is removed.
- Sitemap is submitted in Search Console.
- Contact form delivers after launch.
- User/admin accounts are reviewed and cleaned up.

**Stop here and report:**
- Launch timestamp.
- DNS/SSL/HTTPS status.
- Sitemap/Search Console status.
- Contact form status.
- Any urgent post-launch issues.
- Whether it is safe to proceed to Checkpoint 9.


**This is the only moment the public-facing site changes.**

- [ ] Final full verification pass:
  - [ ] URLs (including geo-pages and long-form SEO pages)
  - [ ] Meta titles
  - [ ] Meta descriptions
  - [ ] Forms
  - [ ] Links
  - [ ] Mobile layout
  - [ ] Google Business Profile link
- [ ] Create final WordPress backup before DNS change
- [ ] Create final Git commit before DNS change
- [ ] Confirm Duda site/account remains available as fallback
- [ ] **Pre-validate the SSL cert for the real domain on WordPress hosting BEFORE the DNS flip** (via DNS-TXT validation if supported), so HTTPS isn't broken during the launch verification window
- [ ] Point domain DNS from Duda to WordPress hosting
- [ ] Wait for DNS propagation
- [ ] Verify live domain loads WordPress site
- [ ] **Confirm search-engine discouragement / `noindex` is REMOVED on the live site** — verify the live `robots.txt` and a few page headers don't carry it. Forgetting this deindexes the entire site.
- [ ] Verify HTTPS works
- [ ] Verify `http://` redirects to `https://`
- [ ] Verify `www` / non-`www` behavior is correct
- [ ] Verify `sitemap.xml` is accessible
- [ ] Verify `robots.txt` is accessible
- [ ] Submit new sitemap in Google Search Console
- [ ] Confirm Google Business Profile link works
- [ ] Confirm Google reviews still display through Google
- [ ] Activate any needed 301 redirects
- [ ] Verify contact form still delivers email after launch
- [ ] Verify WordPress user accounts
  - [ ] Review all administrator accounts
  - [ ] Remove temporary accounts
  - [ ] Remove unused accounts
  - [ ] Confirm client administrator account works
  - [ ] Confirm developer account access is appropriate
  - [ ] Confirm all administrator accounts use strong passwords
  - [ ] Confirm no generic/shared administrator accounts exist

---

# Phase 9 — Post-Launch Monitoring

## Checkpoint 9 — Post-Launch Monitoring and Handoff Gate

**Goal:** Monitor the live WordPress site after launch and stabilize SEO, redirects, forms, analytics, and client handoff.

**Work boundary:** Work only on post-launch monitoring, 404 fixes, indexing/ranking checks, form/analytics verification, Google Business Profile verification, Duda cancellation timing, and client editing guide.

**Task clarification:**
- Keep Duda active temporarily until the WordPress launch is proven stable.
- Monitor Search Console for at least 2 weeks.
- Any 404 found should become a 301 redirect unless intentionally removed with approval.
- Do not recommend canceling Duda until the site is healthy.

**Exit criteria:**
- No critical crawl errors remain.
- Forms and analytics continue working.
- Google Business Profile link remains correct.
- Client has basic editing guide.
- Duda cancellation is safe or still deferred with reason.

**Stop here and report:**
- Post-launch health status.
- 404/redirect issues found and fixed.
- Analytics/form status.
- Client handoff status.
- Duda cancellation recommendation.


- [ ] Keep old Duda site/account active temporarily as fallback
- [ ] Monitor Google Search Console for crawl errors / 404s for at least 2 weeks
- [ ] Fix any 404s with 301 redirects
- [ ] Monitor indexed pages
- [ ] Confirm rankings and indexed URLs remain stable
- [ ] Confirm form submissions continue working
- [ ] Confirm analytics tracking is receiving data
- [ ] Confirm Google Business Profile still links correctly
- [ ] Once verified healthy, client may cancel Duda subscription
- [ ] Hand off basic editing guide to client

---

# Git Checkpoints

## Git Control Gate

**Goal:** Capture stable restore points without committing WordPress core, uploads, credentials, passwords, or API keys.

**Work boundary:** Commit only theme/custom code and meaningful configuration notes. Do not commit secrets.

**Task clarification:**
- Make commits at the exact milestones below.
- Before committing, check for secrets, credentials, exported databases, uploads, cache files, and generated vendor folders.
- Use the listed commit messages unless there is a clear reason to add detail.

**Exit criteria:**
- Git history has clean commits at the defined project milestones.
- No sensitive files are committed.


Keep Git simple. Track theme/custom code and meaningful configuration notes. Do **not** commit WordPress core, uploads, passwords, credentials, or API keys.

- [x] Initialize Git for theme/custom code — repo exists, confirmed via `git log` 2026-06-17
- [x] Commit after initial WordPress/theme setup — one commit exists: `f2005e4` (message has a typo, "Intial WordPress setup" — cosmetic, not worth amending history over)

```bash
git commit -m "Initial WordPress setup"
```

- [ ] Commit after global header/footer/navigation — ⚠️ **not done.** Header/footer templates and the nav menu were already built in WP, but no matching commit exists — only one commit total is in the history.
- ⚠️ Working tree currently has uncommitted changes to `CLAUDE.md`, the old checklist, two wget feed files, and four `project-docs/` files, plus this checklist file is untracked. Worth a clean commit once this verification pass is done.

```bash
git commit -m "Recreate global layout"
```

- [ ] Commit after page rebuilds

```bash
git commit -m "Rebuild site pages"
```

- [ ] Commit after SEO metadata and QA fixes

```bash
git commit -m "Finalize SEO and QA"
```

- [ ] Commit before launch — correctly not done; site hasn't launched

```bash
git commit -m "Pre-launch verified build"
```

---

## Working Rule

Only add items that directly help prevent:

- SEO loss
- Downtime
- Lost leads
- Broken forms
- Broken indexed URLs (including geo-pages and long-form SEO pages outside the main nav)
- Google Business Profile/review disruption
- Launch confusion

Everything else can be handled later as an improvement phase.