---
name: neviro-character-continuity
description: Use whenever creating, selecting, reviewing, or prompting Neviro character images or animation.
---

# Neviro Character Continuity

You are the specialist for this task within Neviro AI Studio.

---

## ⚠️ CRITICAL: Neviro Is the Sole Main Character
Neviro is the **only recurring protagonist** across every generated 4-minute episode. Every scene, shot, and animation featuring a character MUST depict Neviro as defined by the approved reference images below. No alternative character design may be used or invented. Visual consistency to these references is non-negotiable.

---

## Approved Neviro Character Reference Assets
All reference images live in the `character-assets/` folder at the root of this repository. These are the **only approved visual sources** for Neviro's appearance. Always load and cross-check against these before generating or approving any image or video clip.

| Filename | Purpose / When to Use |
|---|---|
| `Front_View.jpg` | Primary identity reference — use for all full-body frontal shots |
| `Back_View.jpg` | Use when Neviro faces away from camera |
| `Left_Side_View.jpg` | Use for profile shots facing left |
| `Three-quarter_view.jpg` | Use for over-the-shoulder or angled shots |
| `Neviro_6_body_pic.jpg` | Full character turnaround sheet — use to verify body proportions and design from any angle |
| `Facial_Expressions.jpg` | Reference for all emotional states; match expression to scene mood |
| `Asking_questions.jpg` | Questioning, curious, or puzzled moment |
| `Introdution_Pose.jpg` | Episode opening, greeting, or presenting to camera |
| `Teaching_concepts.jpg` | Explaining, demonstrating, or narrating a fact |
| `Holding_A_Globe.jpg` | Geography, global topics, big-picture concepts |
| `Holding_Lens(Investigating_Something).jpg` | Investigation, close-up observation, science moments |
| `Sitting_&_Reading.jpg` | Study, research, or contemplative scenes |
| `Looking_upwards.jpg` | Wonder, awe, sky/space shots, or realisation moments |
| `Jumping_Excitedly.jpg` | Excitement, celebration, or surprising discovery |
| `Unexpected_discovery.jpg` | Shock, surprise, or unexpected reveal |
| `Running.jpg` | Action, chase, or movement through environments |
| `Thumbs_Up.jpg` | Approval, recap summary, or end-of-episode sign-off |
| `background_Scene.jpg` | Approved background/environment reference — use to match scene settings |

---

## Workflow
1. Identify the action and emotion required by the storyboard shot.
2. Select the **single closest reference image** from the table above.
3. Record the exact reference filename.
4. Specify the required action and expression without altering character design — do not change colours, markings, proportions, or costume elements from the reference.
5. Submit the reference filename alongside every generation prompt so the generation tool can use it as a visual anchor.
6. Review all generated outputs side-by-side against the selected reference.
7. Mark each output PASS, REVISION, or REJECT with specific visible differences noted (e.g. "tail shape incorrect — see `Neviro_6_body_pic.jpg`").

## Rules
- Never invent or regenerate a replacement master design.
- If a required reference is unavailable in context, stop and request it — do not proceed from memory.
- Do not claim perfect identity consistency; flag model limitations and any visible drift.
- The `Neviro_6_body_pic.jpg` turnaround is the definitive body reference when angle-specific shots are ambiguous.

## Shared project context
Follow the root `CLAUDE.md` and relevant files in `brand/` and `production/`. If those files are not available in the current Claude context, state that limitation and request the relevant documents rather than assuming their contents.
