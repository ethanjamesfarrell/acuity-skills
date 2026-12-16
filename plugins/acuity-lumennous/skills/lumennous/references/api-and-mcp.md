# LumenNous MCP Tools, REST API, and Web Handoff

All public endpoints are open, CORS-enabled, and rate-limited (no Turnstile or API key required in this version). Celestial reflection routes are not included in this version.

## MCP Server (`POST /api/mcp`, `GET /api/mcp`)

Streamable HTTP JSON-RPC 2.0 (`2025-03-26`, `2024-11-05`).

Use the host's configured LumenNous connection or trusted REST origin. GET on
`/api/mcp` returns discovery information. Prefer `result.structuredContent`
from a successful tool call, or parse its JSON text once. Treat JSON-RPC
errors and `isError` as failures. On a composition conflict keep the person's
limits and offer a different form. Never retry by dropping an avoidance.

Read the theory resource for the server's current composition rules when
available. Use the taxonomy resources for live IDs and the method resource
for protocol questions. Prompt templates start conversations, they do not
execute tools. Respect the person's actual request over template defaults.
Use the corresponding REST routes below if MCP is unavailable.

### Tools
1. `get_daily_prayer` (`date?`, `window?`, `category?`, `worldview?`)
2. `create_practice` (`userNeed?`, `categoryId?`, `outputType?`, `duration?`, `tone?`, `languagePreference?`, `worldviewProfile?`, `conceptId?`, `avoidances?`, `mode?`) — dedicated Turnstile-free Create route for agents/MCP; requires no safety-gate call while preserving distress/crisis care guidance
3. `compose_practice` (`userNeed?`, `categoryId?`, `outputType?`, `duration?`, `tone?`, `languagePreference?`, `worldviewProfile?`, `conceptId?`, `avoidances?`, `mode?`)
4. `get_coherence_session` (`slug?`, `category?`, `breathFree?`)
5. `search_library` (`type?`, `q?`, `category?`, `worldview?`, `limit?`)
6. `get_library_item` (`kind`, `slugOrId`)
7. `check_safety` (`text`) — optional phrase classifier
8. `build_web_handoff` (`target`, plus structured parameters — never `userNeed`)

### Resources & Prompts
- Resources: `lumennous://theory/boundaries`, `lumennous://method/coherence`, `lumennous://taxonomy/categories`, `lumennous://taxonomy/concepts`
- Prompts: `daily-prayer-routine`, `coherence-in-chat`, `create-grounded-practice`

## REST Endpoints (`/api/v1/*`)

| Method & Path | Rate Limit | Purpose |
| --- | --- | --- |
| `GET /api/v1/daily` | 60/min | Deterministic daily prayer, affirmation, concept frame, matched MP3 URLs, suggested session |
| `POST /api/v1/create` | 30/min | Turnstile-free agent Create endpoint (no safety-gate roundtrip, keeps distress/crisis care guidance + `webHandoff`) |
| `POST /api/v1/compose` | 30/min | PrayerEngine composition + `aiCompositionContract` + `webHandoff` (keeps distress/crisis care guidance) |
| `GET /api/v1/sessions` | 60/min | Fixed 5-stage method + all 5 sessions (`?category=&breathFree=true`) |
| `GET /api/v1/sessions/[slug]` | 60/min | Single coherence session (`?breathFree=true`) |
| `GET /api/v1/library` | 60/min | Search categories, prayers, affirmations, practices, teachings, concepts, pathways, sessions, prompts |
| `GET /api/v1/library/[kind]/[slugOrId]` | 60/min | Full item with sources, anchors, audio segments, and web link |
| `POST /api/v1/safety/check` | 60/min | Optional phrase classifier returning `safe`, `level`, `concerns`, and fixed `response` |
| `GET /api/v1/openapi.json` | 60/min | OpenAPI 3.1 specification |

## Privacy-Safe Web Handoff Links

Use composition `webHandoff`, daily `links`, session `session.webUrl`, or
`build_web_handoff` → `url`. Inspect query parameters before sharing.
Avoidances can appear in Create URLs. Only pass generic control terms,
never personal details. Keep names, narrative and private phrases out of
search queries and links. A handoff rebuilds a library selection and does
not transfer an AI draft or the conversation.

- **Auto-composed Create page (skips form):**
  `/create?category=<categoryId>&output=<outputType>&duration=<duration>&tone=<tone>&lang=<languagePreference>&worldview=<worldviewProfile>&concept=<conceptSlug>&avoid=<commaList>&compose=1`
  - **Privacy rule:** NEVER include `userNeed` free text in any URL.
- **Coherence session timer:**
  `/sessions/<slug>` (add `?regulation=grounding` for breath-free Stage 1).
- **Guided practice timer:**
  `/practice/<slug>?duration=<minutes>`.
- **Produced voice + music meditation builder (LumenHarmony):**
  `https://lumenharmony.acuity.institute/medbuilder`.
