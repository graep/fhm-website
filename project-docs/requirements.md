# Requirements — FHM Heating & Air WordPress Rebuild

## Business Goals

1. Move off Duda (expensive, limited editability) onto WordPress (client-editable, expandable)
2. Preserve 100% of existing SEO standing — no ranking loss
3. Preserve Google Business Profile connection and review visibility
4. Give the client a site they can maintain themselves after handoff
5. Zero disruption to the business during the migration

---

## Non-Negotiable Constraints

These cannot be compromised under any circumstances:

- **Domain stays the same** — `fhmheatingandair.com`, client-owned, untouched until DNS swap
- **Duda site stays live** throughout the entire build
- **All 23 indexed URLs** must exist in WordPress at the same slug, or be 301'd — no 404s at launch
- **Meta titles and descriptions** must match the original exactly, per page
- **Google Business Profile** must remain connected to the same URL
- **DNS swap is the only public change** — one event, fully verified, not incremental

---

## Functional Requirements

### Global
- Header with logo, phone number (tap-to-call), and navigation on every page
- Footer with logo, address, phone, copyright, and Google review badge on every page
- Navigation: Home, Services dropdown (Heating and Air, Gas Piping, Service and Repair, Trane Products), Service Area, About, Gallery, Financing, FAQ, Resources, Contact Us
- Plumbing page nav inclusion: **TBD with client** (page is indexed, currently not in nav)
- Mobile-responsive layout matching original at all breakpoints

### Per Page
- Exact URL slug match with live Duda site
- Exact meta title match
- Exact meta description match
- H1/H2 structure preserved
- All body copy, images, and alt text preserved
- All CTAs and internal links functional

### Contact Page
- Contact form rebuilt natively in WordPress (not Duda's form)
- Form submissions stored in WordPress database (backup against email delivery failure)
- Email delivery via authenticated SMTP (not PHP mail())
- SPF/DKIM/DMARC configured for fhmheatingandair.com

### Analytics & Tracking
- GA4 installed (Duda's integration does NOT carry over automatically)
- GTM installed if currently in use (confirm with client)
- All tracking verified via GA4 DebugView before launch

---

## Non-Functional Requirements

| Requirement | Target |
|---|---|
| PageSpeed (mobile) | ≥ current Duda score |
| PageSpeed (desktop) | ≥ current Duda score |
| Core Web Vitals | Passing |
| Uptime during build | 100% (Duda site never touched) |
| SEO impact at launch | Zero meaningful loss |
| Client editability | Full — no developer needed for content updates |

---

## Business Information (NAP — must be consistent site-wide)

| Field | Value |
|---|---|
| Business Name | FHM Heating & Air |
| Phone | (828) 859-9867 |
| Address | 1081 S. Trade St., Tryon, NC 28782 |
| Service Area | Boiling Springs, SC · Tryon, NC · Western Carolinas region |
| Google Review Link | `https://maps.app.goo.gl/uwpNJgYk2Ub2FcZz6` |
| In business since | 2014 |
| Experience claim | 20 years |
| Partners | Trane, Mitsubishi |

---

## User Roles

| Role | Needs |
|---|---|
| Site visitor | Find services, call the business, submit contact form |
| Client (site owner) | Edit page content, add images, update contact info without developer help |
| Developer (you) | Build, configure, and hand off — then removed from access |

---

## Known Content on the Site

### Services offered:
- HVAC repair, maintenance, installation (any brand)
- Ductless / mini-split installation
- Retrofit and replacement
- New home and whole-home installation
- Ductwork
- Gas piping (furnaces, fireplaces, gas stoves)
- Plumbing (drain cleaning, repair, installation, water heater replacement)
- Emergency repair

### Page-level meta data captured (from live site):

| Page | Meta Title | Meta Description |
|---|---|---|
| Home | HVAC Services, Plumbing Services \| FHM Construction Heating & Air \| Boiling Springs, SC & Tryon, NC | Trusted HVAC & plumbing services in Tryon, NC. Quality repairs for residential & commercial. Emergency services available. Learn more! |
| Heating and Air | HVAC Repair, Mini Split Installation \| FHM Construction Heating & Air \| Boiling Springs, SC & Tryon, NC | Expert HVAC repair, maintenance & installation services. Contact us today for HVAC Repairs and Mini split installations. |
| Plumbing | Professional Plumbing Services \| FHM Construction Heating & Air \| Boiling Springs, SC & Tryon, NC | Reliable plumbing services in Tryon, NC & Western Carolinas. Drain cleaning, repair, installation & water heater replacement. Contact licensed plumbers for solutions. |

*Remaining 20 pages: meta data to be recorded during Phase 1 / Phase 3 content mapping.*

---

## Future Features (Discussed, Not In Scope for v1)

- Blog / resources content expansion
- Online scheduling / booking integration
- Customer portal
- Expanded service area pages (currently 6 geo-pages, could be extended)
- WooCommerce for parts/products (not discussed — noted as growth possibility)
