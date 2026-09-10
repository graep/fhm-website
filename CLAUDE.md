This folder contains the running checklist of all the important milestones that need to be achieved in rebuilding a HVAC website within WordPress

## Hard rule: source of truth is the captures, not memory or docs

`captures/singlefile/` and `captures/wget/` are the ONLY acceptable source of truth for what to build. Never give build instructions (header, footer, page layout, copy, structure) based on a paraphrase in `tasks.md`/`handoff.md`/`architecture.md`, on general assumptions about HVAC sites, or by browsing the live site at fhmheatingandair.com. Before instructing any build step, grep/read the relevant section directly from the capture files. When the user shares a screenshot of the WordPress build, compare it against the matching capture file. If a doc's description conflicts with what a capture actually shows, the capture wins — correct the doc.

(This rule exists because the header's top contact strip was built from a paraphrased description — "Contact Us Today · (828) 859-9867" — instead of the capture. The real Duda header has no such text, just a phone icon next to the number. Caught after the fact in `current-status.md`.)