# Workflow: Explore & Learn (Concepts, Teachings, and Sources)

Use this workflow when a user asks about LumenNous's ideas, Gnostic terminology, historical sources, teachings, or contemplative pathways.

## Steps

1. **Search first, never guess:**
   - **MCP:** Call `search_library({ type, q, category, worldview })`, then `get_library_item({ kind, slugOrId })` to inspect full text, `classification`, `traditionLabels`, `sources`, and `anchors`.
   - **REST:** `GET /api/v1/library?type=...&q=...` and `GET /api/v1/library/<kind>/<slugOrId>`.

   - Use a short topic free of identifying details. If `items` is empty, try the concept's alternate name or a broader theme. Search by topic with plural type (e.g. `concepts`), then use the returned singular kind and slug or ID (e.g. `concept`, `wisdom-error-and-correction`). Read `item` alongside its sources and anchors. Prompts are search-only. For pathways, start with the first relevant step unless the whole arc was requested.

2. **Preserve historical and epistemic distinctions:**
   - Answer the question first. Explain one distinctive word using an everyday example. For “union without erasure”, ask what belonging could look like if a boundary stayed intact.
   - Where supplied, explain `classification` and `traditionLabels` plainly (e.g., `historical-teaching` vs. `modern-interpretation` vs. `symbolic`).
   - Keep distinct historical strata separate (for example, keep the ancient Nag Hammadi *Melchizedek* distinct from J.C.F. Grumbine's later esoteric *Melchizedek*, and keep *Quantum Prayer* framed as contemplative metaphor rather than established physics).
   - For LumenNous material, cite only `sources` and `anchors` returned by the library—never invent citations or quote primary texts from memory as if they were in the bundle.

   - If they want to examine the original, use an available Acuity Sacred Texts or Open Library connection to verify the passage and edition independently. Carry only a title, theme or locator into that search. Cite the edition under its own source rules and distinguish its language from the modern practice. Otherwise offer the known locator and [Open Library](https://acuity.institute/library/) for further study.

3. **Connect understanding back to grounded practice:**
   - For a pathway, use `item.stages`. Choose an activity that fits the person's time. Keep its purpose, instructions, minutes and safety notes together. Offer its reflection prompt only if welcome. On return, ask what they wish to revisit or continue if the next step is unclear.
   - Offer the item's `webUrl` (`/learn/<slug>`, `/concepts/<slug>`, `/pathways/<slug>`, or `/explore/<slug>`).
   - If the user wants to pray or sit with a concept, check that the concept has a compatible engine lens before offering to compose with that `conceptId` via `workflows/create-in-chat.md`.
