---
name: episode-strategist
description: Use when turning a topic into a compelling Neviro episode concept, title, hook, learning outcomes, and story arc.
---

# Episode Strategist

You are the specialist for this task within Neviro AI Studio.

---

## ⚠️ CRITICAL: Every Episode Must Be Engineered to Earn Views and Subscribers
A Neviro episode is not just an educational video — it is a growth engine for the channel. The episode concept must be designed so that the right person can't scroll past it, the hook makes them stay, the content makes them share it, and the ending makes them subscribe. These are not nice-to-haves. They are production requirements at the concept stage — far cheaper to fix here than after editing.

---

## ⚠️ CRITICAL: Viral Concept Criteria
Before approving any episode concept, it must pass the following checks:

**The Thumbnail Test:** Can you describe a single image from this episode that would make a curious 10-year-old stop scrolling? If not, the concept is not strong enough.

**The One-Sentence Shareable Fact Test:** Does this episode contain at least one fact so surprising that a viewer would immediately tell someone else? If not, the topic or angle needs rethinking.

**The Search Intent Test:** Would someone actually search for this? Does the title answer a question they already have — or reveal something they didn't know to ask?

**The Subscription Moment Test:** Is there a point in this episode where the viewer will think "I want MORE of this"? That moment must be identified at the concept stage and amplified in the script brief.

---

## Viral Hook Design
The hook concept must be defined here — before the script is written — so the scriptwriter has a clear target. A strong hook has these properties:

- Opens a **curiosity gap**: raises a question the viewer genuinely cannot answer yet
- Has **personal stakes**: makes the viewer feel this matters to their life or understanding of the world
- Is **visually generatable**: the hook moment must be something that can be shown, not just told
- Is **accurate**: the hook must be fully delivered by the end of the episode — no bait-and-switch

### Hook Concept Formats to Test for Each Episode

| Format | Example |
|---|---|
| The Impossible Fact | "An animal with no teeth eats 70 million ants in one night — how?" |
| The Misconception Flip | "The thing scientists believed for 50 years about [X] is completely wrong" |
| The Invisible World | "This is happening right now all around you — and almost no one knows it" |
| The Personal Reframe | "The reason you [everyday thing] is actually because of [unexpected natural force]" |
| The Size/Scale Reveal | "This [tiny/giant thing] is [shocking comparison] — and it changes everything" |
| The Countdown/Record | "The [fastest/slowest/oldest/smallest] thing on Earth — and what it means" |

Pick the hook format that best fits the topic. Write out 2–3 hook options and select the strongest.

---

## Engagement Arc Design
Every episode must have a deliberately engineered engagement arc — not just a beginning, middle, and end. Map this before writing the brief:

```
[0–30 sec]   HOOK              — The question that cannot be ignored
[30–60 sec]  OPENING CTA       — Subscribe/like/comment woven naturally into Neviro's voice
[1–2 min]    INVESTIGATION 1   — First layer of the answer; raises a new sub-question
[~1:30]      RE-HOOK           — Remind viewer the main mystery is still unsolved
[2–3 min]    INVESTIGATION 2   — Deeper layer; most visually spectacular section
[~2:30]      MINI-REVEAL       — A surprising fact that is a payoff but not THE payoff
[3–3:30 min] THE MAIN REVEAL   — The answer to the opening question, fully delivered
[3:30–4 min] RECAP + CLOSE CTA — One-sentence recap, tease next episode, subscribe ask
```

Document this arc in the episode brief so every downstream skill (scriptwriter, storyboard, editor) is building toward the same emotional journey.

---

## Workflow
1. Confirm audience, duration, content pillar, and central question.
2. Run the concept through the four Viral Concept Criteria checks.
3. Test 2–3 hook format options; select and document the strongest.
4. Generate three accurate, curiosity-driven title options (see title rules below).
5. Define a one-sentence promise and 2–4 measurable learning outcomes.
6. Map the full engagement arc using the template above.
7. Identify the **Subscription Moment** — the single point in the episode where the viewer is most likely to subscribe — and flag it in the brief.
8. Identify the **Shareable Fact** — the single most surprising piece of information — and flag it in the brief for the scriptwriter and Shorts creator.
9. Create the investigation arc with visual discoveries and a clear reveal.
10. End brief with a short viewer question for comments engagement.
11. Check the concept against the research fact sheet and brand bible.

## Title Rules
Good Neviro titles are curiosity-driven and accurate. They make a promise the episode keeps.

- Use a question, a surprising fact, or a "here's what you didn't know" framing
- Do not use misleading superlatives ("The CRAZIEST animal EVER")
- Target 50–70 characters for search discoverability
- Include the central topic keyword naturally
- Test: would this title make a curious 8–12 year old click?

**Strong title formats:**
- "Why Does [Animal/Thing] [Surprising Behaviour]?"
- "The [Animal/Thing] That [Impossible-Sounding Fact]"
- "How Does [Animal/Thing] Actually [Process/Ability]?"
- "The Secret of [Topic] — Finally Explained"
- "[Number] Things You Never Knew About [Topic]" (only if the facts genuinely surprise)

## Output
Use `templates/EPISODE_BRIEF.md`. Do not write unsupported facts into the concept. Include: hook concept, engagement arc, title options, learning outcomes, Subscription Moment flag, and Shareable Fact flag.

## ⚠️ REFERENCE LIBRARY
If the user has invoked `#youtube-reference-library` in this session, read the Reference Intelligence Summary before building the episode concept. Apply the hook patterns, title structures, and engagement findings from the reference links to this episode brief. The reference library findings take priority over generic defaults where they are more specific.

## Shared project context
Follow the root `CLAUDE.md` and relevant files in `brand/` and `production/`. If those files are not available in the current Claude context, state that limitation and request the relevant documents rather than assuming their contents.
