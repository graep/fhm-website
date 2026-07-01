# Decisions — FHM Heating & Air WordPress Rebuild

---

## Hosting & Environment

### Decision: Use Bluehost temp URL as staging (not a separate staging environment)
**Chosen:** Build on the Bluehost temp URL (`gxg.gum.mybluehost.me`)  
**Rejected:** Bluehost's built-in Staging tool  
**Why:** Bluehost Staging clones an existing live WordPress site and pushes back to it. There is no existing live WordPress site to clone — this is a ground-up rebuild from Duda. The temp URL IS the staging environment for a reverse migration. Using the Staging tool would add unnecessary complexity.

**Critical at launch:** Both WordPress Address and Site Address (Settings → General) must be updated from the temp URL to `https://www.fhmheatingandair.com` at cutover. Forgetting either one locks the site or breaks it.

---

## Theme & Builder

### Decision: Hello Elementor + Elementor Pro Essential
**Chosen:** Hello Elementor (free theme) + Elementor Pro Essential ($59/yr)  
**Rejected:** Astra + Elementor Free, Bricks, block theme  
**Why:** Hello Elementor is intentionally blank — it hands all design control to Elementor and produces no conflicting theme styles. Elementor Pro Essential is required because:
- The Nav Menu widget (required for the Services dropdown) is Pro-only
- Theme Builder (required for custom header/footer) is Pro-only
- Without Pro, the header/footer must be hacked through the theme, which is slower and harder for the client to maintain
- $59/yr is a legitimate client project expense

**No child theme created** — with Hello + Elementor Pro, all design lives in Elementor templates. A child theme is only needed if customizing PHP/theme files, which is not planned.

### Decision: Elementor Editor v3 widgets + Containers (Flexbox)
**Chosen:** Complete v3 widgets inside Containers  
**Rejected:** Full v4 (Atomic) widget set  
**Why:** New installs default to Editor v4 (Atomic) as of April 2026. v4 is leaner but still maturing — no Grid yet, thin widget set, imperfect v3↔v4 style sync. For a small business HVAC site, the v3 widget set is battle-tested and complete. Containers (Flexbox) are the 2026 standard for layout regardless of widget version. Recommended: build with v3 widgets + Containers, optionally use v4 Variables for the brand palette.

---

## SEO Strategy

### Decision: Match all 23 indexed URLs exactly — rebuild or 301
**Why:** Google has all 23 URLs in its index. Any URL that returns 404 after launch loses its ranking signal permanently. "The site only has 13 pages" is the wrong mental model — crawl the sitemap, not the nav.

### Decision: Build 301 redirect map in Phase 1, not Phase 6
**Why:** Phase 1 is when Search Console data is in front of you and all indexed URLs are known. Starting the redirect map then (even if empty) forces you to account for every URL before building, not after.

### Decision: Trailing slash must match what Google has indexed
**Why:** Duda and WordPress differ on trailing slashes by default. Even if the slug matches, `/page` vs `/page/` produces a 301 on every single page request — that's a 301 chain on a supposedly clean migration. The WordPress permalink setting must be configured to match the form Google currently has indexed, and verified with a crawl.

---

## Page Inventory

### Decision: Add Plumbing to the Services dropdown in the rebuild
**What's known:** `/plumbing` is live, indexed at sitemap priority 1.0, has its own meta title and description, and has full page content. On the original Duda site it is NOT linked from the navigation — it has always been a navigation orphan there.  
**Chosen (2026-06-18):** Add Plumbing to the Services dropdown in the WordPress rebuild, alongside Heating and Air, Gas Piping, Service and Repair, and Trane Products.  
**Why:** Client decision. This also retroactively confirms the nav structure already built in WordPress staging — Plumbing was added to the Services dropdown there during Phase 4 before this decision was formally recorded (see `current-status.md`); that build choice was correct and needs no rework.

---

## Content

### Decision: Do not recreate the "New Paragraph" footer text
**What it is:** The live Duda footer contains stray text reading "New Parag...raph" — a leftover from a Duda editor placeholder that was never cleared.  
**Decision:** Omit entirely. It is not real content. Do not include it in the footer build.

---

## Security & Email

### Decision: Use authenticated SMTP — not PHP mail()
**Why:** WordPress's default PHP `mail()` function is unreliable and frequently flagged as spam. For a contact form on a client site where leads are the primary conversion, email delivery failure = lost business. Use Postmark, SES, or SendGrid with verified SPF/DKIM/DMARC. Also enable form submission storage in the WordPress database as a secondary backup.

### Decision: Remove developer access to Search Console and Analytics post-launch
**Why:** Client peace of mind and security hygiene. Developer was added as Full (Search Console) and Viewer (Analytics) only for the migration. These should be removed at the end of Phase 9 as a proactive trust-building gesture — not waited to be asked.

---

## Important Assumptions

1. The client's domain registrar allows DNS changes — not locked to Duda's registrar services.
2. The client has or will set up Google Search Console and Analytics; if neither exists, they need to be created before Phase 1.
3. The contact form's destination email address needs to be confirmed with the client before building the form.
4. The existing GA4 / GTM IDs need to be provided by the client — they are not publicly discoverable.
5. The Duda site will remain accessible as a rollback option through at least Phase 9 monitoring period.
