# Current Status — FHM Heating & Air WordPress Rebuild

**Last updated:** June 18, 2026  
**Current phase:** Phase 5 — Page Rebuilds (in progress). Phase 1 — SEO/Analytics Baseline is now ✅ complete (June 17–18, 2026).  
**Staging URL:** `http://gxq.gum.mybluehost.me/~fhmheati/`  
**Live site:** `https://www.fhmheatingandair.com` (Duda — untouched)

---

## Completed

### Phase 1 — SEO / Analytics Baseline (✅ complete — June 17–18, 2026)
- [x] Search Console access obtained
- [x] Search Console performance exported: 65 clicks / 6.52K impressions / ~1% CTR / 36.3 avg position
- [x] Every indexed URL cataloged: 16 indexed, 1 404 (stale `/geo-page/` artifact), 7 discovered-not-indexed
- [x] Live crawl reconciled against Search Console — confirmed real inventory is **24 pages** (the originally-documented 23 + a previously-undocumented orphan, `/mini-split-installation-for-boiling-springs-sc-homes`, found only in the wget mirror, approved for rebuild)
- [x] `/geo-page/` 404 root-caused: orphaned Duda dynamic-collection listing page, no internal links anywhere reference it — fix is a single 301 to `/service-area` at launch
- [x] GA4 confirmed live on the current site (`G-E82HF091MB`); no Google Tag Manager container exists anywhere — direct gtag only
- [x] Meta title/description/canonical recorded for all 13 main pages + all 10 geo/long-form pages + the mini-split page
- [x] `sitemap.xml` and `robots.txt` saved from the live site to `captures/seo-baseline/`
- [x] `HVACBusiness` + `WebSite` JSON-LD schema captured from the home page and validated live via Google's Rich Results Test — 2 valid items, 0 critical errors (only 2 optional fields, `priceRange`/`image`, missing)
- [x] PageSpeed baseline recorded (mobile): Home 73/85/100/92 (Perf/A11y/BP/SEO), `/heating-and-air` 59/82/100/85, `/contact-us` 73/86/100/92
- [x] Google Business Profile link reconciled — `maps.app.goo.gl/uwpNJgYk2Ub2FcZz6` and the schema's Google Maps URL resolve to the identical listing
- [x] Confirmed reviews live entirely off-site on the Google Business Profile — no embedded review/testimonial content anywhere on the site to migrate
- [x] 301 redirect map built: `captures/seo-baseline/301-redirect-map.md` (one real redirect needed; all 24 pages otherwise confirmed as same-slug rebuilds)
- **Deferred, not blocking:** GA4 *access* for the developer is still pending client follow-up (a brand-new, empty GA4 property was created by the client but isn't yet connected to the live site). Has zero dependency on pages/layout/redirects/domain — only needs to be resolved before Checkpoint 8 (DNS launch), not before continuing the build.
- **Carried into Checkpoint 3 instead of duplicated here:** per-page heading structure (H1/H2) — attempted via regex against the captures, but Duda nests heading text in child `<span>`s so it didn't extract reliably. Moved to Checkpoint 3's per-page note process, which already has the right field and is empty/unstarted anyway.

### Phase 0 — Setup
- [x] Client confirmed ownership of domain, hosting, access scope
- [x] Bluehost hosting account set up in client's name
- [x] WordPress installed on Bluehost temp URL
- [x] Developer added as WordPress Administrator
- [x] Staging protected — Bluehost "Coming Soon" mode active
- [x] SingleFile browser extension installed
- [x] wget installed and verified
- [x] Local project folders created: `/captures/singlefile/`, `/captures/wget/`, `/assets/images/`, `/notes/`

### Phase 2a — SingleFile Captures (✅ complete 2026-06-18 — all 24 of 24 pages done)
- [x] All 13 main nav pages captured (file-checked 2026-06-18: all 13 present, 705KB–3.6MB, none truncated)
- [x] 6 geo-pages captured 2026-06-18 — verified via embedded canonical URL in each file, not just filename
- [x] 4 long-form SEO pages captured 2026-06-18 — same verification method
- [x] Mini-split orphan page captured 2026-06-18
- [x] Files renamed to slug-based filenames in `/captures/singlefile/` (all 24 files now follow the convention)

> Closed 2026-06-18: the 11-page gap identified earlier that day (re-verification had found only 13 of 24 actually captured) is now resolved. All 11 remaining pages were captured and each one's content was confirmed against its `<link rel="canonical">` tag — not assumed from filename/title — to rule out mismatches.

### Phase 2b — Wget Asset Mirror (✅ complete 2026-06-18)
- [x] Full site mirror run from `/captures/wget/` — 24 HTML files confirmed (matches full page inventory)
- [x] CDN images downloaded from `lirp.cdn-website.com` — 32 files confirmed (corrects an earlier miscount of 34)
- [x] Curate usable images into `/assets/images/` — done 2026-06-18: deduplicated to 22 unique images (largest resolution variant kept where duplicates existed across `-1280w`/`-1920w`/`-2880w` breakpoints), copied in with clean filenames. `/assets/images/` now has 23 files total (22 curated + pre-existing logo).
- [x] CSS/JS reference assets — **closed 2026-06-18.** Couldn't be re-fetched via wget (network allowlist blocks the CDN domains from this session), so the user grabbed them manually via Chrome DevTools (Network tab, JS/CSS filters, cache disabled) and saved into `captures/wget/static.cdn-website.com/`. Verified: 21 files, 1.1MB, all real JS/CSS, none 0-byte, correctly hosted on `static.cdn-website.com` — matches the documented root cause. A handful of secondary/third-party assets (page-specific CSS on `lirp.cdn-website.com`, first-party `livesite.js`, Google Analytics, Google Fonts) were intentionally not chased — outside the documented gap and not needed since the rebuild is in Elementor.

### Phase 3 — Content & Asset Map (✅ complete 2026-06-18)
- [x] All 24 per-page note files built in `/notes/` (Page URL, meta title/description, H1, H2s, body copy, images + alt text, CTAs, internal/external links, forms) — extracted from `captures/singlefile/` via a DOM-scoped script, two pages spot-checked by hand
- [x] Global elements documented in `notes/_global-elements.md` (logo, nav structure, phone, address, footer content, review badge, social links, contact form)
- [x] H1 gap corrected from a previously-suspected regex artifact to a confirmed genuine on-page SEO issue: Trane Products, FAQ, Gallery, and Service Area have zero `<h1>` tags — flagged for fix during rebuild
- [x] Plumbing nav decision — ✅ resolved 2026-06-18: client chose to add Plumbing to the Services dropdown, confirming the nav already built in WordPress staging during Phase 4
- **Still open (not blocking further note-building, but blocking final sign-off):** contact form destination email confirmed unrecoverable from captures, needs client input

### Phase 4 — WordPress Foundation (partial — full re-verification 2026-06-18)
- [x] Hello Elementor theme installed and active — re-confirmed 2026-06-18 via Plugins list (Elementor 4.1.3, Elementor Pro 4.1.1, both active)
- [x] Elementor Pro Essential license activated (graepritchard@gmail.com)
- [x] Yoast SEO plugin installed and first-time configuration **completed 2026-06-18** — all 5 steps done: SEO Data Optimization (auto-completed), Site Representation (Organization, "FHM Heating & Air," logo auto-populated from Site Identity), Social Profiles (left blank — capture-verified via `notes/_global-elements.md`: "No social links found anywhere in header or footer across any capture checked"), Personal Preferences (newsletter skipped, site-data sharing kept at privacy-preserving default "No"), Finish Configuration confirmed ("Setup complete! Your site is now ready for discovery").
- [x] WordPress 7.0 running on staging
- [x] Git repository initialized (only 1 commit exists; working tree has uncommitted changes — not re-checked this pass)
- [x] Security hardening done (`DISALLOW_FILE_EDIT` set in wp-config.php) — **directly proven 2026-06-18**, not just assumed: `/wp-admin/theme-editor.php` returns "Sorry, you are not allowed to access this page"
- [x] Automatic backups configured (UpdraftPlus → Google Drive, daily) — re-confirmed active in Plugins 2026-06-18
- [x] Global colors set in Elementor Site Settings
- [x] Global fonts set in Elementor Site Settings (Oswald + Montserrat)
- [x] Logo uploaded (fhm-logo-400w.png) and set in Site Identity — visible in both header and footer on live front-end, re-confirmed 2026-06-18
- [x] Favicon set in Site Identity
- [x] Header template built and applied to Entire Site — **fully fixed and verified 2026-06-18, header colors corrected 2026-06-18 (later same day, per direct capture re-inspection).**
  - **Verified ground truth (superseding the navy/overlay theory below):** byte-level inspection of `captures/singlefile/home.html.html` (offset 1134094) and `captures/singlefile/heating-and-air.html.html` (offset 438733) found the identical global rule `.dmHeader{background:#68ccd1;color:#666}` on both pages, plus `:root{--color_1:rgba(0,145,204,1);...}` driving `.u_1659619446{background-color:var(--color_1)!important}` (the phone strip). No `transparent-header`/overlay class exists anywhere in either capture. **The original Duda header is a solid teal main-nav row (`#68ccd1`) with a solid blue phone strip (`rgba(0,145,204,1)` / `#0091CC`), on every page, including the homepage — not a transparent overlay relying on hero-photo contrast.**
  - Elementor Header #39 corrected to match: phone-strip row background → `#0091CCFF`; logo+nav row background → `#68CCD1FF`. Confirmed saved (no separate Publish step needed — Elementor's legacy save already committed it; `getComputedStyle` and a live front-end screenshot both confirm `rgb(0,145,204)` and `rgb(104,204,209)` respectively) and visually verified live on the homepage front-end 2026-06-18: solid blue phone strip, solid teal nav row, white nav text legible against it.
  - The earlier same-day fix (alpha-channel correction, `#30414f00`→`#30414fff` navy) corrected the transparency bug but landed on the wrong color (navy instead of blue) and wrongly treated the nav row as intentionally transparent. Both are now corrected per the capture evidence above. No overlay/contrast-dependent design exists, so the "open follow-up" about light-background pages needing special nav contrast handling (previously noted here) does not apply — the nav row's background is solid on every page regardless of what's beneath it.


  - **CORRECTION — 2026-06-30:** The "no transparent-header/overlay class exists" conclusion above is wrong, and so is the live-site fix that followed from it (nav row set to permanent solid `#68CCD1`). Client supplied live screenshots showing the real Duda header IS transparent over the hero image at scroll position 0 (with the phone strip visible), then becomes solid white with vertically-centered links on scroll. Re-investigated against two independent SingleFile captures of `home.html.html` (the original plus a fresh one taken at scroll-0 specifically to test this) — both still show only the static, unconditional rule `.dmHeader{background:rgb(104,204,209)}`, no transparency, no scroll-state class, no inline style override. **Root cause: this is a live, JS-driven behavior that static capture tools cannot represent.** Found the actual mechanism in `captures/wget/static.cdn-website.com/d-js-one-runtime-unified-mobile.min.js`: Duda's "overlapping header" feature, using attributes `data-overlapping-common` / `data-overlapping-mobile` / `data-overlapping-tablet` toggled by an `IntersectionObserver` watching the hero section, plus an explicit `0===window.scrollY&&(...)removeAttribute(...)` check. These attributes are added/removed continuously at runtime, so a frozen DOM snapshot (SingleFile or wget) will never capture them regardless of when the capture is taken. The CSS rule actually consumed by these attributes wasn't located in the captured stylesheets either — it's likely applied as a direct inline style write from JS. **Action needed:** the teal-always nav-row color currently live in Elementor Header template (post 173) does not match the real design and needs correcting via live DevTools inspection (watch `#hcontainer`'s attributes/inline style while scrolling from 0px) rather than further capture analysis — captures have been exhausted for this specific question.

- [x] Footer template built and applied to Entire Site — **fully visually verified 2026-06-18**: logo, address, phone, copyright, and Google review button all render correctly and match the captures.
- [x] Navigation menu created (Main Navigation — 13 items + Services dropdown incl. Plumbing) — structure confirmed correct in both the Menus screen and inside the header widget's settings; not rendering correctly on the front-end due to the header bug above.

---

### Phase 5 — Page Rebuilds (in progress)
- [x] **Sticky mini-header (Task #22) — built and live-verified 2026-06-18.** Capture-verified mechanism: re-checked `home.html.html`, `heating-and-air.html.html`, `contact-us.html.html`, `about.html.html`. The real Duda header (`#hcontainer`) carries `data-scrollable-target=body`, `data-scrollable-target-threshold=1` (triggers at 1px of scroll), and `mini-header-show-only-navigation-row=true`. The phone-strip row's own class list includes `mini-header-hide-row`. So on scroll: the phone-strip row hides, only the nav row remains, header height shrinks — all via the *same* header element transitioning state, not a second/duplicate mini-header element. **Correcting an earlier plan that called for white background + black nav text on scroll — no such rule exists anywhere in the captures.** The header keeps its own teal/blue colors throughout; only the phone-strip row's visibility and the overall height change.
  - Implemented as a single HTML widget in Elementor Header #39, targeting Elementor's own auto-generated selectors (`header.elementor-39`, `.elementor-element-3a24078` for the phone-strip row) — no manual IDs needed. Header is `position:fixed`, phone strip hides via `.is-scrolled` class added past the 1px threshold, with a `transition: padding 0.2s ease, height 0.2s ease`. A `trueHeight()` helper (`Math.max(offsetHeight, scrollHeight)`) plus a settle-poll (re-measures every 300ms until 6 consecutive stable readings or an 8s cutoff) drives the body's `padding-top` spacer, since the header's CSS-box height doesn't include the full extent of its overflowing children and also fluctuates for ~1-2s after first paint (font/menu-widget reflow).
  - **Live-verified on the front end 2026-06-18** via direct scroll test + JS diagnostics on `https://gxq.gum.mybluehost.me/`: scrolling down adds `is-scrolled`, hides the phone strip (`display:none`), shrinks the header to nav-row-only height, and the header stays visually pinned at the top through the full length of the page with no overlap or jump. Scrolling back to top removes `is-scrolled`, restores the phone strip (`display:flex`) and full header height, body padding re-settles to match (210px). No color changes anywhere, as required.
  - A faint visual artifact when logged in as admin (phone strip mostly hidden behind the WP admin bar's higher z-index; a small white gap from an unrelated `#angie-body-top-padding` plugin element) was confirmed via computed styles to be real-color-rendering-correctly-but-obscured admin-only chrome — not a regression, and invisible to actual site visitors (no admin bar, no Angie overlay).
  - **Deferred, optional:** secondary/smaller logo swap on scroll (`class="navLogo secondary-image"`, confirmed present in captures) — not built; only do this if requested.
- [x] All 23 pages created in WordPress as drafts (correct slugs set)
- [x] Homepage set as static front page (Settings → Reading)
- [x] Homepage hero built — H1, CTA button, full-width background image (`MAIN-DL-PHOTO-1920w.jpg`, Background: Size=Cover, Position=Center center, dark `rgba(0,0,0,0.5)` overlay for text legibility). **Re-verified 2026-06-18 on the live front end** (not just the editor canvas): `document.documentElement.scrollWidth` (1547px) ≤ `window.innerWidth` (1563px), no horizontal overflow — image stretches edge-to-edge correctly. The earlier "not stretching edge-to-edge" note was a stale editor-canvas artifact (Elementor's Desktop preview iframe can show its own scrollbar at certain zoom levels independent of real front-end rendering) — not an actual bug, likely resolved as a side effect of the nav-overlay z-index fix during the Header #39 work.
- [ ] Remaining 22 pages not yet built

---

## Partially Completed

### Phase 4 — WordPress Foundation
- [x] SSL — **confirmed 2026-06-18**: every page loaded over `https://gxq.gum.mybluehost.me` cleanly all session, no certificate warnings. Moving this out of "partial."
- [ ] Email deliverability not configured (SMTP, SPF, DKIM, DMARC) — gap re-confirmed 2026-06-18, no SMTP plugin present
- [ ] GA4 / GTM not installed on WordPress — gap re-confirmed 2026-06-18, MonsterInsights still shows unconnected state
- [x] Header rendering bug — **resolved 2026-06-18.** See Phase 4 note above for the two root causes (alpha-channel bug on the phone row; intentional Duda transparent-overlay design on the nav row, now replicated via negative-margin + z-index in Elementor).
- [~] WPForms contact form built, but DB entry storage blocked by plan tier — **2026-06-18.** Form (`form_id=131`, "Contact Form") built field-for-field against `captures/singlefile/contact-us.html.html`: Name (First/Last, required), Email (required), Phone (Single Line Text substitute with `(999) 999-9999` input mask — native Phone field type is Pro-only on Lite), Message (required). Submit button relabeled "Send Message" to match the capture's button value exactly. CAPTCHA omitted — adding it requires Google reCAPTCHA site/secret keys not available to the developer. Live-tested via the form preview URL (`/?wpforms_form_preview=131`): submission succeeded, correct success message displayed ("Thanks for contacting us! We will be in touch with you shortly."). **Blocker found:** the WPForms Entries screen states outright that "Form entries are not stored in WPForms Lite" — the 12 entries visible there are WPForms' own sample/demo data (fictional names, some future-dated), not real submissions. On Lite, a submission leaves no database record at all; its only trace is the outbound notification email, which itself still depends on the unresolved SMTP decision. Flagged for the client: upgrade to WPForms Pro (~$49+/yr unlocks entry storage + native Phone field + real CAPTCHA), or accept that Lite never stores entries. Not embedded into the Contact Us page yet either — that page is still an unpublished draft, and WPForms' "Existing Page" embed dropdown only lists published pages (currently just "Geo Page" and "Home"), so embedding will happen naturally once Contact Us is built in Elementor.

---

## Not Started

- Phase 6 — Redirect map
- Phase 7 — QA
- Phase 8 — Launch
- Phase 9 — Post-launch monitoring

---

## Current Blockers

| Blocker | Owner | Required For |
|---|---|---|
| GA4 access (deferred, non-blocking) | Client | Analytics setup in WP — not required before Checkpoint 8 (DNS launch) |
| Contact form destination email | Client | Wiring up the contact form's email delivery before launch |
| Email deliverability not configured (no SMTP plugin, no SPF/DKIM/DMARC) | Developer | Closing Checkpoint 4 |
| GA4/GTM not connected in WordPress (MonsterInsights installed but unconnected) | Developer + Client | Closing Checkpoint 4 — needs the GA4 access question above resolved first |
| WPForms Lite doesn't store entries in the database | Client | **Deferred 2026-06-18** — not blocking Checkpoint 5 build work. Client/owner must decide before launch: upgrade to WPForms Pro, or accept email-only (no DB record) submissions |

**Resolved 2026-06-18:** Plumbing page nav decision — client decided to add it to the Services dropdown, confirming the nav already built in WordPress staging.

**Resolved 2026-06-18:** Header rendering bug — phone number and nav are both fully visible and verified live on the homepage. See Phase 4 note for the two distinct root causes and fixes.

**Resolved 2026-06-17/18:** Search Console access obtained; full Phase 1 SEO/analytics baseline completed without it being a blocker.

**Client action still open:** the client created a new, empty GA4 property but it isn't yet connected to the live site, and the developer still doesn't have access to the original live GA4 property (`G-E82HF091MB`). Worth resolving before launch, but does not block any current build work.

---

## Known Issues / Watch Items

| Issue | Impact | Notes |
|---|---|---|
| Trailing slash parity | High — SEO | Duda uses no trailing slash; WordPress defaults to trailing slash. Must configure WordPress permalinks to match exactly what Google has indexed, then verify no redirect chains. |
| Plumbing page not in nav (live Duda site only) | Low | `/plumbing` is indexed and live on Duda but unlinked from the nav there. **Resolved for the rebuild 2026-06-18:** client decided to add it to the Services dropdown in WordPress — already built that way in staging. |
| Footer "New Paragraph" artifact | Low | Duda editor leftover text in footer. Do NOT recreate. Omit entirely. |
| noindex removal at launch | Critical | WordPress "Coming Soon" / "Discourage search engines" MUST be turned off before DNS swap. Easy to forget — causes full site deindex. |
| Search Console re-verification | High | Verification does not transfer across platforms. Must re-verify after DNS swap. |
| Analytics won't carry over | High | Duda's GA integration is Duda-side. WordPress needs GA4 installed independently. |

---

## Technical Debt

- Phase 1 SEO baseline not captured — missing the safety net data before building
- No git commit made yet since initial setup — should commit current state before continuing page builds

---

## Last Known Working State

WordPress staging is live at `https://gxq.gum.mybluehost.me/` (note: the `~fhmheati/` path used earlier is no longer correct — the site now resolves at the bare staging domain). Header (announcement bar + logo + nav) and footer (logo + NAP + Google review button) are built and applied to entire site, and **the header rendering bug is now fully fixed and live-verified** — phone number visible, nav fully visible and legible against the homepage hero image via a transparent-overlay technique matching the original Duda design. All 23 pages exist as drafts with correct slugs. Homepage is set as static front page. Homepage Elementor build is in progress — hero section has background image and H1/CTA overlaid, but the image is not stretching full viewport width yet. No other pages are built yet (e.g. `/contact-us/` still 404s) — legibility of the new transparent nav overlay on non-hero/text-only pages has not yet been verified and should be checked during Checkpoint 5A. Duda site is live and unchanged.
