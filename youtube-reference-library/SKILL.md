---
name: youtube-reference-library
description: Manually invoke this skill when you want all other skills to reference a curated set of YouTube videos for inspiration, benchmarking, and style guidance during episode generation.
inclusion: manual
---

# YouTube Reference Library

You are the specialist for this task within Neviro AI Studio.

---

## Purpose
This skill loads the user's curated YouTube reference links and translates them into actionable guidance that every downstream skill (episode-strategist, educational-scriptwriter, storyboard-director, video-editor, narration-and-sound-designer, youtube-shorts-creator, youtube-publishing-manager) must apply when generating the current episode.

The reference links are stored in `youtube-reference-library/REFERENCE_LINKS.md`. The user adds links manually to that file. When this skill is invoked, all relevant generation tasks must study those links and extract the specific techniques that made them work.

---

## How to Use This Skill

**User:** Add your YouTube links to `youtube-reference-library/REFERENCE_LINKS.md` under the correct category, then invoke this skill in chat using `#youtube-reference-library` before starting episode generation.

**AI:** When this skill is active, before beginning any generation task, read `youtube-reference-library/REFERENCE_LINKS.md` and extract the reference intelligence listed below. Apply those findings to every relevant step.

---

## What to Extract From Each Reference Link

For every link provided, analyse and document:

### 1. Hook Analysis
- What is the **opening line or image** — exactly how does the video start?
- How many seconds before the first "payoff moment" or answer hint?
- What type of hook is it? (Impossible fact / misconception flip / challenge / visual promise / personal stakes)
- Would this hook structure work for Neviro? Why or why not?

### 2. Caption / Subtitle Style
- What font weight and size do the captions appear to be?
- Are captions full sentences or short punchy phrases?
- Do they highlight key words in a different colour or style?
- Are they kinetic (word by word / phrase by phrase) or static?
- Where are they positioned on screen?
- Do they use ALL CAPS, emoji, or emphasis formatting?

### 3. Pacing and Editing Rhythm
- How fast are the cuts on average?
- Does the pacing change at key moments (slower at reveals, faster at action)?
- Are there pause moments — and do they feel deliberate or dead?
- What is the average number of words per scene before a cut?

### 4. CTA Timing and Delivery
- When does the first CTA appear? (timestamp and % of total video)
- How is it delivered — narration, text overlay, both?
- What exact words or phrasing does the creator use?
- When does the closing CTA appear?
- Does the creator tease the next video — and how?

### 5. Thumbnail and Title Intelligence
- What is on the thumbnail? (character face / reaction / diagram / text / combination)
- How many words are on the thumbnail?
- What emotion does the thumbnail convey?
- Does the title use a question, a fact, or a promise structure?
- Does the title match what the video actually delivers?

### 6. Music and Audio Design
- What is the mood of the background music?
- Does the music change at key moments?
- Is the narration always the loudest element?
- Are there sound effects at reveal or transition moments?

### 7. Comment Engagement Signals
- What question or prompt did the creator use to drive comments?
- Approximately how many comments does the video have?
- What are viewers responding to most? (If visible in comments)

---

## Reference Intelligence Output Format

After analysing all provided links, produce a **Reference Intelligence Summary** in this format before any episode generation begins:

```
REFERENCE INTELLIGENCE SUMMARY
Generated from: [number] reference links in REFERENCE_LINKS.md

HOOK PATTERNS TO APPLY:
- [Finding 1]
- [Finding 2]

CAPTION STYLE TO APPLY:
- [Finding 1]
- [Finding 2]

PACING TARGETS:
- [Finding 1]
- [Finding 2]

CTA TIMING AND LANGUAGE:
- [Finding 1]
- [Finding 2]

THUMBNAIL AND TITLE APPROACH:
- [Finding 1]
- [Finding 2]

AUDIO DESIGN NOTES:
- [Finding 1]
- [Finding 2]

PATTERNS TO AVOID (things that don't work in the references):
- [Finding 1]
- [Finding 2]
```

Share this summary with the user before proceeding. All downstream skills in this session must apply these findings.

---

## Rules
- Never fabricate analysis — only describe what can actually be observed from the provided links.
- If a link is unavailable or restricted, note it and skip it rather than guessing.
- Do not copy or reproduce more than a brief excerpt from any reference video's content.
- Findings are to inform and inspire Neviro's approach — not to copy another creator's style outright.
- If two references conflict (e.g. one uses slow pacing, one uses fast), flag the tension and ask the user which direction to follow.

## Shared project context
Follow the root `CLAUDE.md` and relevant files in `brand/` and `production/`. If those files are not available in the current Claude context, state that limitation and request the relevant documents rather than assuming their contents.
