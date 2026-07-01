# Questions for Client — FHM Heating & Air WordPress Rebuild

Running list of everything that needs client input. Batched here so they can all be asked in one sitting rather than one-off interruptions. Update this file as new questions come up or existing ones get answered (move answered items to the bottom under "Resolved" rather than deleting them).

---

## Open

### 1. Contact form destination email
**Question:** Where should contact form submissions on the new site be delivered?
**Context:** The live Duda form encrypts its destination address, so it can't be read directly from any capture. The site's structured data (JSON-LD schema, confirmed in both the SingleFile and wget captures of the homepage) lists a business contact email: `jakefhm@gmail.com`. This is very likely the right address, but it's the published general-contact email, not a confirmed read of the form's actual routing — worth a one-line confirmation rather than assuming.
**Needed by:** Before the contact form goes live (Phase 8 / launch) — not blocking current build work.

### 2. GA4 access
**Question:** Can we get developer access to the original GA4 property (`G-E82HF091MB`) that's currently running on the live site? Alternatively, should we just connect the new empty GA4 property the client already created to the WordPress rebuild instead?
**Context:** Two GA4 properties exist: the original one live on the Duda site now (developer has no access), and a new empty one the client created but hasn't connected anywhere yet.
**Needed by:** Before Phase 9 (post-launch monitoring) — not blocking current build work.

---

## Resolved

### Plumbing page nav placement — resolved 2026-06-18
**Question was:** Should `/plumbing` (live, indexed, but unlinked in the original Duda nav) be added to the Services dropdown in the rebuild, or kept nav-hidden?
**Answer:** Add it to the Services dropdown, alongside Heating and Air, Gas Piping, Service and Repair, and Trane Products. Recorded in `decisions.md`. Confirms the nav structure already built in WordPress staging during Phase 4 — no rework needed.
