# Workflow: Explore & Learn (Concepts, Teachings, and Sources)

Use this workflow when a user asks about LumenNous's ideas, Gnostic terminology, historical sources, teachings, or contemplative pathways.

## Steps

1. **Search first, never guess:**
   - **MCP:** Call `search_library({ type, q, category, worldview })`, then `get_library_item({ kind, slugOrId })` to inspect full text, `classification`, `traditionLabels`, `sources`, and `anchors`.
   - **REST:** `GET /api/v1/library?type=...&q=...` and `GET /api/v1/library/<kind>/<slugOrId>`.

   - Search by topic with plural type (e.g. `concepts`), then use the returned singular kind and slug or ID (e.g. `concept`, `wisdom-error-and-correction`). Read `item` alongside its sources and anchors. Prompts are search-only. For pathways, start with the first relevant step unless the whole arc was requested.

2. **Preserve historical and epistemic distinctions:**
   - State `classification` and `traditionLabels` plainly (e.g., `historical-teaching` vs. `modern-interpretation` vs. `symbolic`).
   - Keep distinct historical strata separate (for example, keep the ancient Nag Hammadi *Melchizedek* distinct from J.C.F. Grumbine's later esoteric *Melchizedek*, and keep *Quantum Prayer* framed as contemplative metaphor rather than established physics).
   - Cite only `sources` and `anchors` returned by the library—never invent citations or quote primary texts from memory as if they were in the bundle.

3. **Connect understanding back to grounded practice:**
   - Offer the item's `webUrl` (`/learn/<slug>`, `/concepts/<slug>`, `/pathways/<slug>`, or `/explore/<slug>`).
   - If the user wants to pray or sit with a concept, check that the concept has a compatible engine lens before offering to compose with that `conceptId` via `workflows/create-in-chat.md`.
