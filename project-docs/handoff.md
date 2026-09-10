# Handoff — FHM Heating & Air WordPress Rebuild

This document gives a brand-new developer or AI agent everything needed to continue this project without the prior conversation history.

---

## What This Project Is

A platform migration for **FHM Heating & Air**, an HVAC and plumbing company in Tryon, NC. The existing site (built on Duda) is being rebuilt in WordPress. The goal is a faithful, SEO-preserving recreation — not a redesign.

**Live site:** https://www.fhmheatingandair.com (Duda — do not touch)  
**WordPress staging:** `http://gxg.gum.mybluehost.me/~fhmheati/`  
**Developer email:** graepritchard@gmail.com

---

## Why It Exists

The client wants to move off Duda for editability and cost reasons. WordPress gives them a platform they can maintain themselves. The migration must preserve all Google rankings, the Google Business Profile connection, and the Google review badge in the footer.

---

## The One Rule

**The live Duda site is untouched until a single, atomic DNS swap.** Everything is built on the Bluehost staging temp URL. The public-facing site changes exactly once — when DNS is pointed from Duda to Bluehost. Not before.

---

## Current Status

**Phase 4 — WordPress Foundation — partially complete.**

Environment is up and ready. No pages have been built yet. See `current-status.md` for the full breakdown of what's done, what's in progress, and what's blocked.

---

## Important Files

| File | Purpose |
|---|---|
| `FHM_WordPress_Rebuild_Checklist_Updated.md` | Master phase-by-phase checklist — source of truth for project progress |
| `project-docs/architecture.md` | Tech stack, URLs, folder structure, page inventory, integrations |
| `project-docs/requirements.md` | Functional and non-functional requirements, NAP data, meta data captured so far |
| `project-docs/current-status.md` | Exact current state, what's done, blockers, known issues |
| `project-docs/decisions.md` | Why major decisions were made — read this before changing anything |
| `project-docs/tasks.md` | Prioritized task list from now through launch |
| `captures/singlefile/` | 23 HTML snapshots of the live Duda pages — visual reference for every rebuild |
| `captures/wget/` | Full site mirror including CDN images |
| `assets/images/` | Cleaned images for use in WordPress |

---

## Critical Facts to Hold

1. **23 pages must be rebuilt or 301'd** — not 13. The nav only shows 13, but the sitemap has 6 geo-pages and 4 long-form SEO pages that are also indexed. All 23 are in `architecture.md`.

2. **Trailing slash must match Google's indexed form.** Duda has no trailing slash. WordPress defaults to trailing slash. Configure WordPress permalinks to match what Google has, then verify with a crawl.

3. **Plumbing page (`/plumbing`) is nav-orphaned.** It's live and indexed but not linked from the nav. The client needs to decide whether to add it to the Services dropdown. Do not build the nav until this is resolved.

4. **The footer has a "New Paragraph" artifact** from Duda. It is NOT real content. Do not recreate it.

5. **Analytics does not carry over.** Duda's GA integration is Duda-side. WordPress needs GA4 installed independently. Get the Measurement ID from the client.

6. **noindex MUST be turned off before DNS swap.** WordPress "Coming Soon" / staging protection is currently ON. Forgetting to turn it off after launch deindexes the entire site.

7. **At DNS cutover, update BOTH WordPress Address AND Site Address** in Settings → General. Forgetting one breaks or locks the site.

8. **SSL pre-validation before DNS flip.** Pre-validate the SSL cert for `fhmheatingandair.com` on Bluehost via DNS-TXT before the DNS change — this ensures HTTPS works the moment the domain resolves.

---

## Immediate Next Steps

In priority order — pick up here:

1. **Send client the Search Console + Analytics access request** (instructions already drafted — see conversation or tasks.md)
2. **Set global colors + fonts in Elementor Site Settings → Global Styles** (use eyedropper on `captures/singlefile/home.html`)
3. **Upload logo** in Elementor Site Settings (use `fulllogo_transparent_nobuffer` from `assets/images/`)
4. **Initialize Git** — track theme/custom code only, first commit: `"Initial WordPress setup"`
5. **Configure security** — add `define('DISALLOW_FILE_EDIT', true);` to wp-config.php, set up backups
6. **Build Header template** in Elementor Theme Builder (top contact strip: phone icon + tap-to-call number only, no text label → logo → Nav Menu widget) — verify structure against `captures/wget/www.fhmheatingandair.com/index.html`, not against this summary
7. **Build Footer template** in Elementor Theme Builder (logo → NAP → copyright → review badge)
8. **Create WordPress navigation menu** (Home, Services dropdown, etc.)

---

## Common Pitfalls

| Pitfall | How to avoid |
|---|---|
| Building pages before global elements | Always build Header/Footer/Nav first — they apply site-wide |
| Setting meta data in Elementor | Wrong tool. Meta titles and descriptions go in Yoast SEO, not Elementor |
| Using legacy Sections/Columns | Use Containers (Flexbox). Sections are the old standard |
| Missing the non-nav pages | The 10 geo/SEO pages are not in the nav but are indexed. They must be rebuilt |
| Skipping Phase 1 SEO baseline | If you skip this, you have no data to verify rankings are preserved post-launch |
| Pointing the domain early | NEVER point `fhmheatingandair.com` to WordPress until all QA is complete |
| Forgetting to turn off noindex | Check this immediately after DNS swap — before announcing anything |
| Using PHP mail() for forms | Use authenticated SMTP. Lost form submissions = lost leads for the client |
| Redirect chains | Every 301 must go directly to the final destination — no A→B→C chains |

---

## Recommended Workflow for a New Session

1. Read `current-status.md` to orient
2. Read `tasks.md` to find the next action
3. Consult `decisions.md` before changing any approach
4. Reference `architecture.md` for all technical specifics (URLs, page inventory, integrations)
5. Use the SingleFile captures in `captures/singlefile/` as the visual ground truth for every page build
6. After completing a milestone, update `current-status.md` and check off items in `FHM_WordPress_Rebuild_Checklist_Updated.md`

---

## Business Contact Info (for forms, NAP, etc.)

| Field | Value |
|---|---|
| Phone | (828) 859-9867 |
| Address | 1081 S. Trade St., Tryon, NC 28782 |
| Google Review Link | `https://maps.app.goo.gl/uwpNJgYk2Ub2FcZz6` |
| Service Area | Boiling Springs SC, Tryon NC, Western Carolinas |
