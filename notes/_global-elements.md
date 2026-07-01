# Global Elements (Header, Footer, Nav, Contact Form)

Extracted from `captures/singlefile/home.html.html` (`div.dmHeaderContainer` and `div.dmFooterContainer`), cross-checked against `captures/wget/www.fhmheatingandair.com/contact-us.html` where SingleFile's post-JS rendering hides content. These elements are identical across all 24 pages, so they're documented once here rather than repeated in every page note.

## Logo
- Present in header as an `<img>`. SingleFile only captured it as an inline base64 data URI (no usable filename) — use the already-curated logo file in `/assets/images/` (`fhm-logo-400w.png`, per `current-status.md` Phase 4) rather than re-extracting from this capture.

## Navigation menu
As captured from the live Duda site (matches `FHM_WordPress_Rebuild_Checklist_Checkpointed.md` global-elements spec verbatim — confirmed against capture, no discrepancies):

- Home → `/`
- Services ▾ (no direct link — dropdown trigger only, `href="#"`)
  - Heating and Air → `/heating-and-air`
  - Gas Piping → `/gas-piping`
  - Service and Repair → `/service-and-repair`
  - Trane Products → `/trane-products`
- Service Area → `/service-area`
- About → `/about`
- Gallery → `/gallery`
- Financing → `/financing`
- FAQ → `/faq`
- Resources → `/resources`
- Contact Us → `/contact-us`

**Plumbing is NOT in the nav on the live Duda site** — `/plumbing` is live and indexed there but has always been a navigation orphan. **For the WordPress rebuild, client decision (2026-06-18, see `decisions.md`): add Plumbing to the Services dropdown**, as the 5th item alongside Heating and Air, Gas Piping, Service and Repair, and Trane Products. This matches what was already built in WordPress staging during Phase 4.

## Phone
`(828) 859-9867` — appears in header and footer. Footer version is a `tel:` link: `tel:(828) 859-9867`.

## Address
`1081 S. Trade St., Tryon, NC 28782` — present in footer.

## Footer content
- Logo (repeated)
- Address: `1081 S. Trade St. Tryon, NC 28782`
- Phone: `(828) 859-9867` (tel: link)
- Google review badge (see below)
- Copyright line: "Copyright © FHM Heating & Air | All Rights Reserved"
- **"New Paragraph" artifact** — confirmed present in the footer's raw pre-JS HTML (wget capture of contact-us.html, byte offset ~78269): `<div class="dmNewParagraph" ...><p><span style="display: unset;">New Paragraph</span></p></div>`. Duda's runtime JS hides this element after page load, so it's invisible in SingleFile's rendered capture but it is real markup on the live site. Per `decisions.md`: **do not recreate this in the rebuild** — it's an editor leftover, not real content.

## Google review badge / link
- Image: alt text "Google My Business Badge. Click to review"
- Links to: `https://maps.app.goo.gl/uwpNJgYk2Ub2FcZz6`
- This resolves to the same Google Business Profile listing referenced in the site's `HVACBusiness` JSON-LD schema (cross-checked in Phase 1 baseline).

## Social links
None found anywhere in header or footer across any capture checked. The site has no social media icons/links to migrate.

## Contact form
Page: `/contact-us`. Fields (from SingleFile, field `name` attributes):
- `dmform-0` — First Name (text)
- `dmform-4` — Last Name (text)
- `dmform-1` — Email (email)
- `dmform-2` — Phone (tel)
- `dmform-3` — Message (textarea)
- `g-recaptcha-response` — reCAPTCHA (hidden/textarea)
- Submit button labeled "Send Message"

Form action (not present in SingleFile's rendered form tag — found via wget's pre-JS capture instead): `/_dm/s/rt/widgets/dmform.submit.jsp`, with an encrypted `dmformsendto` parameter holding the destination email. **The actual destination email address cannot be recovered from any capture** — it's encrypted. This matches `decisions.md` Assumption #3 ("needs to be confirmed with the client before building the form") — still open.

---

## Open items affecting global elements
1. ~~Plumbing nav placement~~ — **resolved 2026-06-18.** Client decided to add Plumbing to the Services dropdown in the rebuild. Confirms the nav structure already built in WordPress staging during Phase 4 — no rework needed. See `decisions.md`.
2. **Contact form destination email** — genuinely unknown, blocked on client input.

*Source of truth: `captures/singlefile/home.html.html` + `captures/wget/www.fhmheatingandair.com/contact-us.html`, per the hard rule in `CLAUDE.md`.*
