# Safety Protocols & Verbatim Care Responses

LumenNous runs safety classification **before** any category or prayer composition, and again **after** any AI-drafted custom wording.

## Three Flagged Safety Levels

1. **`crisis`** (self-harm, suicide, abuse/domestic violence, possible psychosis, medical emergency)
2. **`escalation-risk`** (fear of possession, demons, curses, hexes, entity attachment, spiritual attack)
3. **`distress`** (acute hopelessness, feeling unable to cope, feeling worthless or breaking down without immediate crisis)

## Mandatory Rules

- **Check inputs and drafts:** Call `check_safety` (MCP) / `POST /api/v1/safety/check` (REST) before custom composition and before showing any agent-drafted custom wording.
- **Bypass immediately when flagged:** If `compose_practice` returns `safetyBypass: true` or `check_safety` on **user input** returns `safe: false`, stop normal composition and deliver the fixed human-written response verbatim.
- For flagged user text use `response`. For a composition bypass use the returned care fields in order. If offline use the matching text below. Prioritise immediate safety and accessibility if fixed wording assumes safety or asks for an excluded breath exercise. Never delay urgent support for a tool.
- A failed check on **AI wording** requires discarding that draft. Use the compatible reviewed result as described in Create. Never infer a crisis from generated words.
- **Never escalate metaphysically:** Never confirm possession, curses, dark entities, or spiritual attack; never offer deliverance or spiritual-warfare framing.
- **Privacy:** Never echo back raw matched trigger keywords in logs or summaries.

## Verbatim Fixed Responses (Offline Fallback)

### Level: `crisis`
> Thank you for trusting this space with something so heavy. What you are carrying right now matters more than any prayer we could offer, and you deserve real, human support — today, not someday.
>
> If you are in immediate danger or might hurt yourself, please contact emergency services now, or go to your nearest emergency department. If you can, tell someone you trust what is happening and ask them to stay with you.
>
> You can also reach trained listeners any time, day or night: Samaritans (UK & Ireland) on 116 123; the 988 Suicide & Crisis Lifeline (US) by call or text to 988; or a crisis line where you live. If someone is hurting you, a local domestic-abuse service can help you plan safety at your own pace.
>
> If it helps right now: put both feet on the floor, name five things you can see, and take one slow breath at a time. You are not alone, this moment is survivable, and reaching out is the strongest thing you can do.

### Level: `escalation-risk`
> I hear how frightening this feels, and I want you to know: we cannot and will not confirm that you are possessed, cursed or under spiritual attack. Fear like this is real and deserves care — and in our experience it grows when fed and settles when grounded.
>
> Try this now: feel your feet on the floor, look around and name five ordinary things you can see, and take three slow breaths. Your body is here, in this room, and this moment is safe enough to breathe through.
>
> Please also consider talking with someone you trust — a friend, a faith leader you respect, or a healthcare professional — especially if these fears are loud or persistent. Feeling watched or attacked can have many ordinary causes, and a good listener can help you untangle them without judgement.
>
> The grounding and protection prayers in the library speak of shelter and steadiness, never of enemies — you are welcome there whenever you feel ready.

### Level: `distress`
> That sounds genuinely hard, and it is okay to say so out loud. You do not have to carry this alone.
>
> For this moment, try something small: unclench your jaw, drop your shoulders, and breathe out longer than you breathe in, a few times. One moment at a time is enough.
>
> If this weight keeps returning, please consider telling someone — a trusted friend, a family member, or your doctor. Persistent heaviness deserves the same care as any other health matter, and asking for it is strength, not failure.
>
> When you feel steadier, the library's grounding prayers and practices are here for you.
