# 301 Redirect Map — FHM Heating & Air (Duda → WordPress)

Built 2026-06-18 from the live `sitemap.xml`, Google Search Console's indexed-URL list, and the confirmed 24-page inventory in `FHM_WordPress_Rebuild_Checklist_Checkpointed.md` (Checkpoint 1).

**Default rule:** every real page is being rebuilt at the exact same slug, so no redirect is needed for it — the WordPress URL will be identical to the Duda URL. A redirect entry only exists below for URLs that are NOT being rebuilt at the same slug, or that exist in Search Console/Google's crawl history but aren't real content pages.

## Entries requiring an actual 301

| Old URL (Duda) | New destination (WordPress) | Reason | Status |
|---|---|---|---|
| `/geo-page/` (bare, no city slug) | `/service-area` | Orphaned Duda dynamic-collection "listing" page — no real content, no internal links point to it anywhere in the site, has been a 404 in Search Console since 2024-08-27. Closest equivalent live content is the Service Area page. | Identified 2026-06-17, not yet implemented (staging not built) |

## Pages confirmed as same-slug rebuilds (no redirect needed)

All 24 of the following should resolve at the identical path once WordPress is live. Listed here so it's explicit that "no redirect" was a decision, not an oversight, for each one.

**13 main pages:** `/`, `/about`, `/heating-and-air`, `/gas-piping`, `/service-and-repair`, `/trane-products`, `/plumbing`, `/service-area`, `/gallery`, `/financing`, `/faq`, `/resources`, `/contact-us`

**6 geo-pages:** `/geo-page/tryon-nc`, `/geo-page/boiling-springs-sc`, `/geo-page/landrum-sc`, `/geo-page/columbus-nc`, `/geo-page/saluda-nc`, `/geo-page/hendersonville-nc`

**4 long-form SEO pages:** `/duct-cleaning-and-repair-solutions-for-greenville-sc`, `/emergency-hvac-services-available-in-asheville-nc`, `/gas-piping-and-gas-line-services-in-hendersonville-nc`, `/understanding-plumbing-services-in-spartanburg-sc`

**1 orphan page being formally added:** `/mini-split-installation-for-boiling-springs-sc-homes` (confirmed 2026-06-17, not in old sitemap/Search Console, but the slug is being preserved as-is on rebuild)

## Still needs to happen before this map is "final"

- [ ] Re-verify every slug above survives unchanged once Checkpoint 4/5 staging build is actually complete — this map assumes the plan, not a built-and-confirmed result. If any URL ends up rebuilt under a different slug during the actual page-build phase, add a row to the table above before launch.
- [ ] Re-check Search Console one more time immediately before DNS cutover (Checkpoint 8) for any new 404s or newly-discovered URLs that have appeared since this map was built (2026-06-18).
- [ ] Implement the one real redirect (`/geo-page/` → `/service-area`) in WordPress (e.g. via Redirection plugin or `.htaccess`) during Checkpoint 6.
