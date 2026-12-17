# Daily prayer and recurring pauses

## Set up a routine

Check what the host can schedule and which tools, instructions and delivery
channels are available **during a run**. LumenNous supplies content. Only
the host can schedule it. A prompt template creates no task.

- With working background retrieval, offer one fitting choice. “Would you like a short practice here on weekday mornings, or would you prefer to come back when you feel like it?”
- If the host can run a prompt but cannot call LumenNous, offer an agreed reflection based on a bundled concept. For example, a weekly pause on purpose as service could ask, “What small thing could you freely offer this week?” Label it as a reflection, never a live library pick.
- With reminders only, offer a private nudge with the relevant app link. Be clear that the user opens the practice themselves. Without scheduling, give a reusable prompt or bookmark when a routine is requested.
- Obtain an explicit request covering content, frequency, local time, time zone, destination and any end date. Ask only for missing choices. Respect local daylight-saving changes. Use a discreet title and only agreed preferences needed to honour limits. Never copy a disclosure, names, journal entries, credentials or the chat into a task. If the channel cannot protect the content, offer a neutral reminder instead.
- Check for an existing matching task when possible. Update it only as requested. Resolve ambiguous matches or uncertain creation results before retrying. Report success only after host confirmation, including the schedule, next run if available and how to change, pause or stop it. Honour cancellation without a new invitation.

## What each run should do

Include the relevant instructions below in the task if the host will not load this skill. Carry forward the agreed boundaries and fallback. Never schedule unreviewed content when the runner cannot apply the person's limits. No streaks, guilt or invitations to subscribe again.

- **Prayer.** Fetch the daily selection afresh with the run's local date and window. Follow the checks below.
- **Practice suggestion.** Search LumenNous for `type: "practices"` with the agreed theme. Retrieve the full practice, check suitability and duration, and offer one title, a concrete reason to try it and its timer link. For a three-minute Embodied Coherence session use [Coherence](coherence-in-chat.md) instead.
- **Weekly insight.** Use [Explore](explore-and-learn.md) for one teaching or pathway stage. Give a sourced idea in ordinary language and one optional question. Vary choices using available prior item IDs. Never infer completion from delivery.
- If retrieval fails, the selection conflicts with an avoidance or a required check cannot run, use only the agreed fallback, such as a link to the app. Otherwise report the limitation briefly. Never recycle stale content as today's or silently switch routines.

## Retrieve a daily selection on demand or at run time

1. Use `get_daily_prayer` or `GET /api/v1/daily` with the same optional parameters. Pass the local `date` (`YYYY-MM-DD`) and `window` (`morning` before 12, `day` until 18, then `evening`) when known. Server defaults use UTC. Include `category` (slug, ID or `all`) and `worldview` (`open-universal`, `gnostic`, `esoteric-christian`, `neutral`) only as relevant.
2. Check the returned date and window. The worldview selects the concept frame. Check the actual prayer, affirmation and any audio separately against the person's preferences. Withhold conflicting items. In conversation, offer [Create](create-in-chat.md) as a distinct alternative if needed.
3. Present `prayer.title`, `opening`, `body` and `closing` with space to read. Respect a words-only request. Otherwise add the available `affirmation.text` or one relevant step from `prayer.practiceSteps`. A daily selection is calendar-based. Never interpret it as a sign.
4. For listening use [audio guidance](../references/api-and-mcp.md). To continue on the web, choose `links.todayUrl` or `suggestedPractice.webUrl` where available. For a breath-free session request `get_coherence_session` with the suggested slug and `breathFree: true` and check the returned timer link before sharing it.
