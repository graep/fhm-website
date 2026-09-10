# Tasks — FHM Heating & Air WordPress Rebuild

---

## Completed

- [x] Create and merge master rebuild checklist
- [x] Set up local project folder structure
- [x] Install SingleFile browser extension
- [x] Install and verify wget
- [x] Capture all 23 SingleFile snapshots (renamed to slug-based filenames)
- [x] Run wget site mirror (pages + CDN images)
- [x] Set up Bluehost hosting (client account)
- [x] Install WordPress on staging temp URL
- [x] Install Hello Elementor theme and set as active
- [x] Install Elementor Pro Essential and activate license
- [x] Install Yoast SEO plugin
- [x] Confirm staging indexing protection (Bluehost Coming Soon mode)
- [x] Confirm client ownership and access permissions
- [x] Set global colors + fonts in Elementor Site Settings
- [x] Upload logo + favicon
- [x] Initialize Git repository
- [x] Security hardening (DISALLOW_FILE_EDIT + UpdraftPlus daily backups to Google Drive)
- [x] Build Header template (announcement bar + logo + nav menu)
- [x] Build Footer template (logo + NAP + Google review button)
- [x] Create WordPress navigation menu (Main Navigation)
- [x] Create all 23 pages as drafts with correct slugs
- [x] Set Homepage as static front page

---

## In Progress

- [ ] **Phase 1 — SEO Baseline** (blocked on client)
  - Waiting for Search Console + Analytics access
  - Client instructions drafted and ready to send
- [ ] **Phase 4 — WordPress Foundation** (partially complete)
  - Foundation is up but several items remain before page building

---

## Next Tasks (Priority Order)

### Immediate — do before any page building

1. **Send client the Search Console / Analytics access request**
   - Instructions already drafted in conversation
   - Client adds graepritchard@gmail.com as Full (Search Console) and Viewer (Analytics)

2. **Set global colors + fonts in Elementor Site Settings**
   - Open Elementor → Global Styles
   - Set brand colors and fonts before any page is built so all pages inherit them
   - Use eyedropper on SingleFile home capture to pull exact hex codes

3. **Upload logo in Elementor Site Settings**
   - Primary logo: `fulllogo_transparent_nobuffer` (from `/assets/images/`)
   - Set favicon too

4. **Initialize Git repository**
   - Track theme/custom code only
   - First commit: "Initial WordPress setup"

5. **Configure security hardening**
   - Add `define('DISALLOW_FILE_EDIT', true);` to wp-config.php
   - Configure automatic backups in Bluehost or via plugin

6. **Build Header template** (Elementor Theme Builder → Header)
   - Top contact strip: phone icon (no text label) + tap-to-call "(828) 859-9867", right-aligned — verified against `captures/wget/www.fhmheatingandair.com/index.html`. No "Contact Us Today" or other text in this strip.
   - Logo (linked to homepage)
   - Nav Menu widget with Services dropdown

7. **Build Footer template** (Elementor Theme Builder → Footer)
   - Logo
   - Address: 1081 S. Trade St., Tryon, NC 28782
   - Phone: (828) 859-9867 (tap-to-call link)
   - Copyright text
   - Google review badge → `maps.app.goo.gl/uwpNJgYk2Ub2FcZz6`
   - ⚠️ Do NOT include "New Paragraph" Duda artifact

8. **Create WordPress navigation menu**
   - Home
   - Services (dropdown): Heating and Air, Gas Piping, Service and Repair, Trane Products, [Plumbing — pending client decision]
   - Service Area, About, Gallery, Financing, FAQ, Resources, Contact Us

9. **Git commit: "Recreate global layout"**

### After Phase 1 access granted

10. **Export Search Console data** — indexed URLs, top pages, top queries
11. **Record all meta titles + descriptions** for remaining 20 pages
12. **Record PageSpeed baseline** for Home, service page, Contact
13. **Run Rich Results Test** on Home, service page, Contact — capture schema
14. **Start 301 redirect map** from indexed URL list

### Phase 3 — Content Mapping

15. **Create note file per page** (all 23 pages) — heading structure, copy, images, CTAs, links
16. **Confirm contact form destination email** with client
17. **Confirm GA4 / GTM IDs** with client

### Phase 5 — Page Rebuilds (after global elements done)

18. Build pages in this order (most to least SEO-critical):
    1. Home `/`
    2. Contact Us `/contact-us`
    3. Heating and Air `/heating-and-air`
    4. Gas Piping `/gas-piping`
    5. Service and Repair `/service-and-repair`
    6. Service Area `/service-area`
    7. Plumbing `/plumbing`
    8. Trane Products `/trane-products`
    9. About `/about`
    10. FAQ `/faq`
    11. Financing `/financing`
    12. Gallery `/gallery`
    13. Resources `/resources`
    14. All 6 geo-pages
    15. All 4 long-form SEO pages
19. For each page: set slug → set meta title/description in Yoast → build layout → verify H1 match

### Phase 6 — Redirects

20. Complete 301 redirect map
21. Configure redirects in Yoast or Redirection plugin
22. Generate sitemap.xml via Yoast

### Phase 7 — QA

23. Side-by-side compare all 23 pages vs SingleFile captures
24. Crawl both sites, diff URLs/metas/H1s
25. Test all forms, links, phone links
26. Verify GA4 firing via DebugView
27. DNS pre-work (48hrs before swap): check nameserver vs A/CNAME, lower TTL

### Phase 8 — Launch

28. Final backup + git commit
29. SSL pre-validation via DNS-TXT
30. DNS swap
31. Update WordPress Site Address to `https://www.fhmheatingandair.com`
32. Verify noindex is OFF
33. Submit sitemap to Search Console

### Phase 9 — Post-Launch

34. Monitor Search Console daily for 2 weeks
35. Fix any 404s with 301s
36. Remove developer access from Search Console + Analytics
37. Client sign-off + handoff guide delivery

---

## Milestones

| Milestone | Status |
|---|---|
| Environment ready | ✅ Complete |
| All reference captures done | ✅ Complete |
| SEO baseline recorded | ⏳ Blocked — needs client access |
| Global layout (header/footer/nav) built | ✅ Complete |
| All pages rebuilt | 🔧 In progress — homepage hero being built |
| QA passed | 🔲 Not started |
| DNS swapped | 🔲 Not started |
| Post-launch monitoring complete | 🔲 Not started |

---

## Outstanding Bugs / Issues

None yet — no pages have been built.

---

## Cleanup / Refactoring Opportunities

- Images in `/assets/images/` may need further curation — remove Duda UI chrome and system images, keep only content images
- Git should be initialized before any more WordPress work
- Confirm exact Bluehost temp URL path (the `~username` portion) and document it in architecture.md
- `notes/` folder created at `D:\Projects\FHM website\notes\` — ready for Phase 3 content maps
