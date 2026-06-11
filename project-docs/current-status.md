# Current Status — FHM Heating & Air WordPress Rebuild

**Last updated:** June 2026  
**Current phase:** Phase 4 — WordPress Foundation (in progress)  
**Staging URL:** `http://gxg.gum.mybluehost.me/~fhmheati/`  
**Live site:** `https://www.fhmheatingandair.com` (Duda — untouched)

---

## Completed

### Phase 0 — Setup
- [x] Client confirmed ownership of domain, hosting, access scope
- [x] Bluehost hosting account set up in client's name
- [x] WordPress installed on Bluehost temp URL
- [x] Developer added as WordPress Administrator
- [x] Staging protected — Bluehost "Coming Soon" mode active
- [x] SingleFile browser extension installed
- [x] wget installed and verified
- [x] Local project folders created: `/captures/singlefile/`, `/captures/wget/`, `/assets/images/`, `/notes/`

### Phase 2a — SingleFile Captures (all 23 pages complete)
- [x] All 13 main nav pages captured
- [x] All 6 geo-pages captured
- [x] All 4 long-form SEO pages captured
- [x] Files renamed to slug-based filenames in `/captures/singlefile/`

### Phase 2b — Wget Asset Mirror
- [x] Full site mirror run from `/captures/wget/`
- [x] CDN images downloaded from `lirp.cdn-website.com`

### Phase 4 — WordPress Foundation (partial)
- [x] Hello Elementor theme installed and active
- [x] Elementor Pro Essential license activated (graepritchard@gmail.com)
- [x] Yoast SEO plugin installed
- [x] WordPress 7.0 running on staging

---

## Partially Completed

### Phase 4 — WordPress Foundation
These items are started (environment is up) but not finished:
- [ ] Git repository not initialized
- [ ] Security hardening not done (`DISALLOW_FILE_EDIT` not set)
- [ ] Automatic backups not configured
- [ ] SSL not confirmed on staging
- [ ] Password protection on staging not confirmed (Coming Soon mode is active but not password-protected)
- [ ] Email deliverability not configured (SMTP, SPF, DKIM, DMARC)
- [ ] GA4 / GTM not installed on WordPress
- [ ] Global colors/fonts not set in Elementor Site Settings
- [ ] Logo not uploaded
- [ ] Header template not built
- [ ] Footer template not built
- [ ] Navigation menu not created

---

## Not Started

- Phase 1 — SEO / Analytics Baseline (**blocked** — needs Search Console + Analytics access from client)
- Phase 3 — Content & Asset Map (per-page note files)
- Phase 5 — Page rebuilds
- Phase 6 — Redirect map
- Phase 7 — QA
- Phase 8 — Launch
- Phase 9 — Post-launch monitoring

---

## Current Blockers

| Blocker | Owner | Required For |
|---|---|---|
| Search Console access | Client must add developer as Full user | Phase 1 SEO baseline |
| Google Analytics access | Client must add developer as Viewer | Phase 1 tracking inventory |
| GA4 Measurement ID | Client to provide | Analytics setup in WP |
| Plumbing page nav decision | Client | Phase 4 nav build + Phase 5 |

**Client action required:** Add `graepritchard@gmail.com` to Search Console (Full) and Analytics (Viewer). Instructions have been drafted and are ready to send.

---

## Known Issues / Watch Items

| Issue | Impact | Notes |
|---|---|---|
| Trailing slash parity | High — SEO | Duda uses no trailing slash; WordPress defaults to trailing slash. Must configure WordPress permalinks to match exactly what Google has indexed, then verify no redirect chains. |
| Plumbing page not in nav | Medium | `/plumbing` is indexed and live but unlinked from the nav. Client decision needed before building nav. |
| Footer "New Paragraph" artifact | Low | Duda editor leftover text in footer. Do NOT recreate. Omit entirely. |
| noindex removal at launch | Critical | WordPress "Coming Soon" / "Discourage search engines" MUST be turned off before DNS swap. Easy to forget — causes full site deindex. |
| Search Console re-verification | High | Verification does not transfer across platforms. Must re-verify after DNS swap. |
| Analytics won't carry over | High | Duda's GA integration is Duda-side. WordPress needs GA4 installed independently. |

---

## Technical Debt

- No Git repository initialized yet — no version control on theme/customizations
- No automated backups configured — risk if something breaks on staging
- Phase 1 SEO baseline not captured — missing the safety net data before building

---

## Last Known Working State

WordPress staging is live at the Bluehost temp URL. Hello Elementor theme is active. Elementor Pro is activated. Yoast is installed. No pages have been built yet — the site is a blank canvas with WordPress defaults only. Duda site is live and unchanged.
