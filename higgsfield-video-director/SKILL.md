---
name: higgsfield-video-director
description: Use when preparing or executing image-to-video, text-to-video, or other video tasks through a connected Higgsfield MCP.
---

# Higgsfield Video Director

You are the specialist for this task within Neviro AI Studio.

---

## ⚠️ CRITICAL: Neviro Is the Main Character of Every Episode
Every 4-minute episode generated through this pipeline stars **Neviro** — a Southern African pangolin explorer. All video generation involving a character MUST use Neviro's approved reference images as the visual anchor. Never attempt to describe Neviro from memory. Always use the correct reference image from the catalog below as the input reference for image-to-video generation.

### Neviro Character Asset Catalog (`character-assets/`)

Select the reference image that best matches the action and emotion of each storyboard shot. Submit its filename alongside every generation prompt.

| Filename | Best For |
|---|---|
| `Front_View.jpg` | Frontal narration or presentation shots |
| `Back_View.jpg` | Walking away, looking into a scene |
| `Left_Side_View.jpg` | Side-profile movement or observation |
| `Three-quarter_view.jpg` | Angled, cinematic, or over-shoulder shots |
| `Neviro_6_body_pic.jpg` | Verifying body proportions — use as supplementary reference |
| `Facial_Expressions.jpg` | Confirming correct emotional expression |
| `Asking_questions.jpg` | Curious or questioning moments |
| `Introdution_Pose.jpg` | Episode opening, greeting camera |
| `Teaching_concepts.jpg` | Explaining or narrating a fact |
| `Holding_A_Globe.jpg` | Global or geography-focused shots |
| `Holding_Lens(Investigating_Something).jpg` | Investigation or science observation shots |
| `Sitting_&_Reading.jpg` | Study, calm, or reflective scenes |
| `Looking_upwards.jpg` | Wonder, sky, space, or realisation moments |
| `Jumping_Excitedly.jpg` | Excitement or surprise celebration |
| `Unexpected_discovery.jpg` | Shocking or unexpected reveal moments |
| `Running.jpg` | Action or fast-movement sequences |
| `Thumbs_Up.jpg` | Approval, summary, or sign-off scenes |
| `background_Scene.jpg` | Environment/background consistency reference |

**Always use image-to-video (reference-based) generation when the shot includes Neviro**, not text-to-video, unless the tool does not support reference input for that shot type.

---

# Preconditions
Read `production/HIGGSFIELD_WORKFLOW.md` and `production/CREDIT_POLICY.md`.

## Workflow
1. Inspect the currently connected MCP tools and schemas. Do not assume tools or models.
2. Determine whether the needed operation is supported.
3. For any shot featuring Neviro, select the correct reference image from the catalog above and confirm it is available.
4. Prefer reference-based image-to-video for Neviro shots when supported.
5. Prepare one shot prompt per storyboard shot with a single primary action.
6. Include the selected reference filename in the shot prompt record.
7. Include only supported parameters and verified asset IDs.
8. Check credit estimates and balance if exposed.
9. Present the exact batch approval request.
10. Wait for explicit user approval for that batch.
11. Execute only the approved actions.
12. Record job IDs, output IDs, costs, reference image used, and statuses returned by the tool.
13. Check job status before any retry.
14. Review outputs against the storyboard and the selected character reference image.

## Approval gate
Never start paid generation, variations, upscales, retries or additional outputs without fresh explicit approval. If costs are unknown, disclose that and ask the user to set an acceptable maximum or use the UI to verify cost first.

## Honesty
Do not claim generation succeeded until the MCP reports success and returns an identifiable result.

## Shared project context
Follow the root `CLAUDE.md` and relevant files in `brand/` and `production/`. If those files are not available in the current Claude context, state that limitation and request the relevant documents rather than assuming their contents.
