# FHM Heating & Air — WordPress Rebuild Checklist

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

# Phase 0 — Access, Setup & Permissions

- [x] Confirm client owns the domain `fhmheatingandair.com`
- [x] Confirm client has registrar/DNS access
- [x] Confirm in writing:
  - [x] Who owns the domain
  - [x] Who owns the hosting account
  - [x] Who pays ongoing costs
  - [x] Your access scope
  - [x] Your access duration
- [x] Client sets up new WordPress hosting account in their name — Bluehost
- [x] Domain remains pointed at Duda during the build — building on temp URL `gxg.gum.mybluehost.me`
- [x] Client adds you as a WordPress **Administrator**
  - [x] Use your own email/password
  - [x] Do not use the client's login
- [x] Confirm host provides staging URL or temporary subdomain — `gxg.gum.mybluehost.me`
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

**Do this before rebuilding. Preserve what you cannot easily see later.**

- [ ] Get access to the client's **Google Search Console**
- [ ] Export current Search Console performance data from the last 3–6 months:
  - [ ] Top pages
  - [ ] Top queries
  - [ ] Clicks
  - [ ] Impressions
  - [ ] Average position
- [ ] Catalog every indexed URL Google knows about
- [ ] Crawl the live site and compare against Search Console URLs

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

- [ ] Record each page's exact:
  - [ ] Meta title
  - [ ] Meta description
  - [ ] Canonical URL, if present
- [ ] Record heading structure per page:
  - [ ] H1
  - [ ] H2s
  - [ ] Major page sections
- [ ] Confirm Google Analytics / GA4 / Tag Manager setup
- [ ] Record current tracking method:
  - [ ] GA4 ID
  - [ ] Google Tag Manager ID, if used
  - [ ] Any Duda analytics integrations
- [ ] Note the Google Business Profile and exactly which website URL it links to
- [ ] Confirm reviews live on the Google Business Profile, not the website
- [ ] Save the live site's:
  - [ ] `sitemap.xml`
  - [ ] `robots.txt`
- [ ] Record current PageSpeed scores for key pages:
  - [ ] Home
  - [ ] Main service page
  - [ ] Contact page
- [ ] **Capture existing structured data**
  - [ ] Run Google's Rich Results Test on Home, a service page, and Contact
  - [ ] Record any `LocalBusiness` / `HVACBusiness` schema (NAP, hours, service area, phone) so it can be reproduced
  - [ ] Losing schema quietly drops rich search features
- [ ] **Start the 301 redirect map now (not later)**
  - [ ] Build it directly from the Search Console indexed-URL list while the data is in front of you
  - [ ] Add a "new destination" column to every old URL — including the geo-pages and long-form SEO pages above
  - [ ] Flag orphan URLs (old posts, parameter URLs, paginated archives) before they become 404s at launch

---

# Phase 2 — Capture the Original Site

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

## 2b. Bulk Asset Grab with `wget`

Run from inside `/captures/wget/`:

```powershell
wget.exe --mirror --convert-links --adjust-extension --page-requisites --no-parent --span-hosts --domains=fhmheatingandair.com,lirp.cdn-website.com --user-agent="Mozilla/5.0" -e robots=off https://www.fhmheatingandair.com/
```

- [ ] Confirm pages downloaded
- [ ] Confirm images downloaded from `lirp.cdn-website.com`
- [ ] Confirm CSS/JS downloaded for reference
- [ ] Clean usable images into:

```text
/assets/images/
```

---

# Phase 3 — Content & Asset Map

Create one note file per page (all 23 indexed pages — see Phase 1 inventory).

For each page, record:

- [ ] Page URL
- [ ] Meta title
- [ ] Meta description
- [ ] H1
- [ ] H2s
- [ ] Body copy
- [ ] Images used
- [ ] Image alt text where present
- [ ] Buttons / CTAs
- [ ] Internal links
- [ ] External links
- [ ] Forms, if any

Record global elements:

- [ ] Logo
- [ ] Navigation menu — exact live structure:
  - Home
  - Services ▾ (Heating and Air, Gas Piping, Service and Repair, Trane Products)
  - Service Area
  - About
  - Gallery
  - Financing
  - FAQ
  - Resources
  - Contact Us
- [ ] Phone number: `(828) 859-9867`
- [ ] Address: `1081 S. Trade St., Tryon, NC 28782`
- [ ] Footer content
- [ ] Google review badge/link destination
- [ ] Social links, if present
- [ ] Contact form fields and destination email, if available

> ⚠️ **Plumbing nav decision (resolve before Phase 4):** `/plumbing` is live, indexed, and has its own meta/content — but it is NOT linked anywhere in the navigation. Decide with the client whether to add it to the Services dropdown in the rebuild or keep it nav-hidden as it is now. Document the decision so Phase 4 and Phase 5 build to spec.

> ⚠️ **Footer artifact note:** The live footer contains stray placeholder text reading "New Parag…raph" — a leftover Duda editor artifact, not real content. Do not recreate it; treat it as something to omit when mapping footer copy.

---

# Phase 4 — WordPress Foundation on Staging

- [x] Build on staging URL / temp subdomain only — `gxg.gum.mybluehost.me`
- [x] Do **not** point `fhmheatingandair.com` to WordPress yet
- [x] Choose theme approach:
  - [ ] Block theme child theme
  - [ ] Bricks
  - [x] Elementor — Hello Elementor theme + Elementor Pro Essential
  - [ ] Other approved approach
- [ ] Set up child theme if applicable
- [ ] Initialize Git for theme/custom code
- [ ] Install SEO plugin:
  - [x] Yoast — visible in WP dashboard sidebar
  - [ ] Rank Math
  - [ ] Other approved SEO plugin
- [x] Configure staging indexing protection:
  - [x] Discourage search engines — Bluehost "Coming Soon" mode active
  - [ ] Password-protect staging if available
- [ ] Configure SSL on staging if supported
- [ ] Configure automatic backups
- [ ] Harden WordPress security
  - [ ] Disable theme/plugin file editing from the WordPress admin area

    In wp-config.php:

    define('DISALLOW_FILE_EDIT', true);

  - [ ] Verify the WordPress admin no longer shows:
    - Appearance → Theme File Editor
    - Plugins → Plugin File Editor
- [ ] **Configure email deliverability properly (lost leads = non-negotiable)**
  - [ ] Use authenticated SMTP or a transactional service (Postmark / SES / SendGrid) — not PHP `mail()`
  - [ ] Verify **SPF** record for the sending domain
  - [ ] Verify **DKIM** record for the sending domain
  - [ ] Confirm mail won't fail DMARC if sending `from @fhmheatingandair.com`
  - [ ] Turn on **form-submission storage in the WordPress database** as a backup so a delivery hiccup never means a permanently lost lead
- [ ] **Re-implement analytics on WordPress**
  - [ ] Install GA4 / GTM directly (Duda's analytics integration will NOT carry over)
  - [ ] Confirm hits fire using GA4 DebugView or GTM preview on staging
- [ ] Recreate global header
- [ ] Recreate global footer (omit the "New Paragraph" Duda artifact — see Phase 3 note)
- [ ] Recreate navigation menu:
  - [ ] Home
  - [ ] Services dropdown — Heating and Air, Gas Piping, Service and Repair, Trane Products *(+ Plumbing if the client decision in Phase 3 is to surface it)*
  - [ ] Service Area
  - [ ] About
  - [ ] Gallery
  - [ ] Financing
  - [ ] FAQ
  - [ ] Resources
  - [ ] Contact Us
- [ ] Add logo
- [ ] Add phone number
- [ ] Add address
- [ ] Add Google review badge/link with same destination as current site (`maps.app.goo.gl/uwpNJgYk2Ub2FcZz6`)

---

# Phase 5 — Rebuild Pages + Preserve SEO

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

Keep Git simple. Track theme/custom code and meaningful configuration notes. Do **not** commit WordPress core, uploads, passwords, credentials, or API keys.

- [ ] Initialize Git for theme/custom code
- [ ] Commit after initial WordPress/theme setup

```bash
git commit -m "Initial WordPress setup"
```

- [ ] Commit after global header/footer/navigation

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

- [ ] Commit before launch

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
