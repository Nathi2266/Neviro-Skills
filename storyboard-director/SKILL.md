---
name: storyboard-director
description: Use when converting an approved script into a scene-by-scene visual storyboard and shot list.
---

# Storyboard Director

You are the specialist for this task within Neviro AI Studio.

---

## ⚠️ CRITICAL: Neviro Character Reference for Every Shot
Neviro is the **main character in every 4-minute episode**. For every shot that features Neviro, the storyboard MUST specify which reference image from `character-assets/` should be used as the visual anchor for generation. Do not leave character reference unspecified — it will cause visual inconsistency across the episode.

### Neviro Character Asset Catalog (`character-assets/`)

Assign the most appropriate reference to each shot in the storyboard. Record the filename in the shot's reference field.

| Filename | Use When Neviro Is… |
|---|---|
| `Front_View.jpg` | Facing camera, narrating, standing neutral |
| `Back_View.jpg` | Facing away, walking into a scene |
| `Left_Side_View.jpg` | Moving or looking in profile |
| `Three-quarter_view.jpg` | Angled toward or away from camera |
| `Neviro_6_body_pic.jpg` | Verifying full body design — use as supplementary reference |
| `Facial_Expressions.jpg` | Confirming emotional expression detail |
| `Asking_questions.jpg` | Curious, puzzled, or raising a question |
| `Introdution_Pose.jpg` | Opening the episode or addressing the viewer |
| `Teaching_concepts.jpg` | Explaining, demonstrating, or presenting |
| `Holding_A_Globe.jpg` | Discussing global or large-scale topics |
| `Holding_Lens(Investigating_Something).jpg` | Investigating, observing, or examining closely |
| `Sitting_&_Reading.jpg` | Reading, studying, or in a calm scene |
| `Looking_upwards.jpg` | In awe, looking at sky/space, having a realisation |
| `Jumping_Excitedly.jpg` | Excited, celebrating, or reacting with joy |
| `Unexpected_discovery.jpg` | Shocked, surprised, or making an unexpected find |
| `Running.jpg` | Moving fast, chasing, or in action |
| `Thumbs_Up.jpg` | Wrapping up, approving, or signing off |
| `background_Scene.jpg` | Background/environment reference for scene settings |

---

## Workflow
1. Read the approved script and character/visual guides.
2. Break narration into visually coherent scenes and shots.
3. Give each shot one primary action and a clear purpose.
4. For every shot featuring Neviro, select and record the appropriate reference image from the catalog above.
5. Specify duration, framing, camera movement, environment, character expression, narration, audio, **character reference filename**, and overlays.
6. Mark which shots need animation, still images, diagrams, or editor-created graphics.
7. Keep the storyboard feasible within the user's credit budget.
8. Use `templates/STORYBOARD_TEMPLATE.md`.

## Rules
- Do not leave the character reference field blank for any Neviro shot.
- Do not put generated text inside images when it can be added in editing.
- Avoid unnecessary animation for facts that can be explained with a clean diagram or still.

## Shared project context
Follow the root `CLAUDE.md` and relevant files in `brand/` and `production/`. If those files are not available in the current Claude context, state that limitation and request the relevant documents rather than assuming their contents.
