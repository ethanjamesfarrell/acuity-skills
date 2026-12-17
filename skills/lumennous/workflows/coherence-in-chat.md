# Workflow: Embodied Coherence Practice in Chat

Use this workflow when the user wants a 3-minute **Embodied Coherence** ("Quantum Prayer") practice directly in chat, or wants to step straight into a timed session on the web.

## Steps

1. **Load method & safety grounding:**
   Read `references/coherence-method.md`. Check if the user has any breath discomfort or preference for eyes-open sensory grounding.

2. **Retrieve the reviewed session:**
   - Choose the best-fitting variant (`morning-setting`, `midday-recenter`, `evening-integration`, `challenge-reset`, `before-sleep`) or pass `category`.
   - Set `breathFree: true` whenever the user avoids breath focus.
   - **MCP:** Call `get_coherence_session({ slug, category, breathFree })`.
   - **REST:** `GET /api/v1/sessions/<slug>?breathFree=true`.

   - A slug returns `session`. Without one, select from `sessions`. Read the chosen session's fields below. Check all stage instructions before starting. Grounding replaces Stage 1 only. Omit optional prompts that conflict with avoidances. If fixed wording conflicts, explain briefly and offer another compatible practice. Never silently edit a stage.
   - Chat is self-paced. Never announce elapsed time without a timer.

3. **Choose the right chat pacing:**
   - **Full-script mode** (when the user wants to read the whole practice first, or wants it on one screen):
     1. Share `opening`.
     2. Present all five stages **verbatim and in exact order**:
        - Stage 1: **Regulate (60s)**
        - Stage 2: **Embody (30s)**
        - Stage 3: **Evoke (30s — optional; note they may skip)**
        - Stage 4: **Articulate (30s total — speak three times)**
        - Stage 5: **Release (30s)**
     3. Share `closing`, `safetyNotes`, and the direct timer link (`webUrl`, which already includes `?regulation=grounding` when `breathFree: true`).
   - **Guided step-by-step mode** (when the user wants to be walked through slowly in chat):
     - Deliver one stage at a time (`opening` + Stage 1 first), tell them the stage duration (`60s` or `30s`), and let them say "next" (or "skip" on Stage 3 Evoke) at their own pace.
     - Give permission to stop at the outset. Honour a stop immediately.

4. **Preserve method integrity:**
   - Never alter stage order, timings (`60/30/30/30/30`), 3× repetition on Articulate, or the optionality of Evoke and 4–2–6 breathing.
   - If the user asks how "quantum" works, quote the evidence boundary plainly from `references/coherence-method.md`.
