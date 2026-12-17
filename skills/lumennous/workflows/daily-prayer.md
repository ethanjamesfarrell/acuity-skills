# Workflow: Daily Prayer (Scheduled Routine or On-Demand)

Use this workflow when a user asks for today's prayer or when an agent runs a scheduled daily contemplative routine (e.g., morning orientation, midday pause, or evening rest).

## Steps

1. **Load voice & boundary grounding:**
   Ensure `references/voice-and-style.md` and `references/theory-and-boundaries.md` are active.

2. **Fetch today's deterministic selection:**
   - **MCP:** Call `get_daily_prayer` with optional `date` (`YYYY-MM-DD`), `window` (`"morning"` | `"day"` | `"evening"`), `category` (slug/id or `"all"`), and `worldview` (`"open-universal"` | `"gnostic"` | `"esoteric-christian"` | `"neutral"`).
   - **REST:** `GET /api/v1/daily?window=morning` (or omit `window` to auto-match time of day).

   - Pass the local date and matching window when known. Omit unknown optional arguments. The worldview selects the concept frame. Inspect the actual prayer and affirmation separately. If incompatible, leave out conflicting material and offer a clearly identified Create alternative. Never call a replacement today's selection.

3. **Present quietly and cleanly:**
   - Show the **Title** and **Category** (plus `traditionLabels` if helpful, never pretending it was chosen specifically for the user as a cosmic sign).
   - Present the **Opening**, **Body**, and **Closing** with clean spacing.
   - Unless they want just the prayer, include the available paired **Affirmation** and at most one gentle **Practice** note (`practiceSteps` or `suggestedPractice.webUrl`).
   - If `audioSegments` are returned, mention the optional recorded narration links (`audioSegments[].url`), while keeping silence equally welcome.
   - Offer the `links.todayUrl` or `suggestedSession.webUrl` if they want a timed session on the web.

4. **Routine hygiene:**
   - Never add streaks, guilt ("you missed yesterday"), or divinatory framing ("this arrived for you today").
   - Close simply: invite them to take only what feels honest.
