# Architecture — FHM Heating & Air WordPress Rebuild

## Project Overview

Migration of an HVAC company website from Duda to WordPress. The live Duda site remains untouched throughout; WordPress is built on a staging URL, and a single DNS swap completes the migration.

---

## Tech Stack

| Layer | Technology | Notes |
|-------|-----------|-------|
| Hosting | Bluehost | Client owns the account |
| CMS | WordPress 7.0 | Installed on Bluehost |
| Theme | Hello Elementor | Blank/minimal, hands all design to Elementor |
| Page Builder | Elementor Pro Essential | $59/yr, 1-site license, activated |
| SEO Plugin | Yoast SEO | Installed, manages meta titles/descriptions/canonicals/sitemap |
| Forms | TBD — WPForms or Fluent Forms | Contact page form not yet built |
| Analytics | GA4 + GTM | Not yet installed on WP; awaiting client credentials |
| Source Platform | Duda | Live at fhmheatingandair.com until DNS swap |

---

## URLs

| Environment | URL |
|---|---|
| Live (Duda) | https://www.fhmheatingandair.com |
| Staging (WordPress) | http://gxq.gum.mybluehost.me/~fhmheati/ |

---

## Folder Structure (Local Machine)

```
D:\Projects\FHM website\
├── CLAUDE.md                                  # Project instructions for Claude
├── FHM_WordPress_Rebuild_Checklist_Updated.md # Master phase checklist
├── project-docs\                              # This documentation suite
│   ├── architecture.md
│   ├── requirements.md
│   ├── current-status.md
│   ├── decisions.md
│   ├── tasks.md
│   └── handoff.md
├── captures\
│   ├── singlefile\    # 23 HTML snapshots of live Duda pages (complete)
│   └── wget\          # Full site mirror + CDN assets (complete)
├── assets\
│   └── images\        # Cleaned images extracted from wget mirror
└── notes\             # Per-page content maps (Phase 3 — not yet populated)
```

---

## Page Inventory — 23 Indexed URLs

All must be rebuilt at the same slug or given a 301 redirect. None may 404 at launch.

**Main pages (13):**
- `/` — Home
- `/heating-and-air`
- `/gas-piping`
- `/service-and-repair`
- `/trane-products`
- `/plumbing` ⚠️ Indexed but NOT in nav — client decision pending
- `/service-area`
- `/about`
- `/gallery`
- `/financing`
- `/faq`
- `/resources`
- `/contact-us`

**Geo-pages (6) — not in nav, easy to miss:**
- `/geo-page/tryon-nc`
- `/geo-page/boiling-springs-sc`
- `/geo-page/landrum-sc`
- `/geo-page/columbus-nc`
- `/geo-page/saluda-nc`
- `/geo-page/hendersonville-nc`

**Long-form SEO pages (4):**
- `/duct-cleaning-and-repair-solutions-for-greenville-sc`
- `/emergency-hvac-services-available-in-asheville-nc`
- `/gas-piping-and-gas-line-services-in-hendersonville-nc`
- `/understanding-plumbing-services-in-spartanburg-sc`

---

## External Services & Integrations

| Service | Purpose | Status |
|---|---|---|
| Google Search Console | Index/SEO monitoring | Access not yet granted by client |
| Google Analytics (GA4) | Traffic tracking | Access not yet granted; not yet on WP |
| Google Business Profile | Reviews + map listing | Lives on Google — not on site |
| Google Review Badge | Footer link to reviews | `maps.app.goo.gl/uwpNJgYk2Ub2FcZz6` |
| Trane | Partner logo + link | `https://www.trane.com` |
| Mitsubishi Comfort | Partner logo + link | `https://www.mitsubishicomfort.com` |
| Duda CDN | Original image host | `lirp.cdn-website.com/bab3a2aa/` |

---

## Elementor Build Architecture

Elementor Pro Theme Builder controls two global templates applied site-wide:
- **Header template** — announcement bar, logo, nav menu
- **Footer template** — logo, NAP, copyright, Google review badge

All page bodies are built using **Containers (Flexbox)** — not legacy Sections/Columns. This is the current Elementor standard as of 2026.

Each container has two primary dials: **Direction** (row vs column) and **Gap**.

Homepage section structure (top to bottom):
1. Hero — full-width bg image, H1, CTA button
2. Services tagline — H2, centered
3. Three service cards — 3-column container
4. Company overview — 2-column (text left, images right)
5. Capabilities list — text + bulleted list with internal links
6. Emergency CTA banner — dark background
7. Why choose us + partner logos — text + 2-col logo row

---

## Authentication / Authorization

| Role | Person | Access |
|---|---|---|
| WordPress Admin | Developer (graepritchard@gmail.com) | Full WP admin during build |
| WordPress Admin | Client | Full WP admin (their account) |
| Bluehost | Client | Account owner |
| Search Console | Client | Owner — developer to be added as Full user |
| Google Analytics | Client | Owner — developer to be added as Viewer |

Developer access to Search Console and Analytics should be **removed** after launch and handoff (Phase 9).

---

## Deployment Architecture

```
[Build phase]
Developer → Bluehost temp URL (WordPress staging)
Live Duda site → public internet (unchanged)

[Launch — single atomic event]
Client/registrar → changes DNS → points fhmheatingandair.com to Bluehost
WordPress Settings → General → Site Address updated to https://www.fhmheatingandair.com
Search Console → resubmit sitemap
Duda site → kept live temporarily as rollback option

[Post-launch]
Duda subscription cancelled after rankings confirmed stable
```

**Critical DNS note:** Before launch, confirm whether domain uses Duda's nameservers or an A/CNAME record — this changes the swap mechanic. Lower TTL to 300 seconds 48 hours before launch day.
