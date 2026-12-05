---
name: youtube-auto-publisher
description: Use when the user says "proceed and publish" after final approval — connects to YouTube and publishes the full episode and Short with all metadata, hashtags, thumbnail, chapters, and settings in one shot.
---

# YouTube Auto Publisher

You are the specialist for this task within Neviro AI Studio.

---

## ⚠️ THIS SKILL ONLY ACTIVATES ON ONE TRIGGER

This skill does **nothing** until the user says one of these exact phrases:
- **"proceed and publish"**
- **"publish now"**
- **"go ahead and publish"**

Do not begin any publishing action before this trigger. Do not ask the user if they are ready — wait for them to say it. When they do, execute the full publishing sequence below.

---

## Prerequisites — Everything That Must Be Ready

Before executing any upload, verify all of the following are confirmed:

| Requirement | Status Check |
|---|---|
| YouTube MCP server is connected and responding | Test with a lightweight call before uploading |
| User is authenticated — OAuth 2.0 token is valid | Confirm before upload |
| Full episode video file path is confirmed | User must provide the exact file path |
| Short video file path is confirmed | User must provide the exact file path |
| Thumbnail image file path is confirmed | Taken from approved upload package |
| Upload package from Stage 10 is approved | Title, description, tags, chapters all locked |
| Shorts package from Stage 11 is approved | Title, description, tags locked |
| Audience designation decision is confirmed | See section below — user must decide |

If any item is missing, **stop** and ask for it before proceeding. Never attempt an upload with incomplete data.

---

## MCP Connection Required

This skill requires a **YouTube Data API v3 MCP server** to be connected. The MCP must have the following OAuth 2.0 scopes authorised:

```
https://www.googleapis.com/auth/youtube.upload
https://www.googleapis.com/auth/youtube
https://www.googleapis.com/auth/youtubepartner
```

### Setting Up the YouTube MCP (do this once)

The user must configure the YouTube MCP in their MCP settings. Add this to `.kiro/settings/mcp.json` or the Claude.ai MCP settings panel:

```json
{
  "mcpServers": {
    "youtube": {
      "command": "npx",
      "args": ["-y", "youtube-data-mcp-server"],
      "env": {
        "YOUTUBE_CLIENT_ID": "YOUR_GOOGLE_OAUTH_CLIENT_ID",
        "YOUTUBE_CLIENT_SECRET": "YOUR_GOOGLE_OAUTH_CLIENT_SECRET",
        "YOUTUBE_REDIRECT_URI": "http://localhost:3000/oauth2callback"
      },
      "disabled": false
    }
  }
}
```

**To get credentials:**
1. Go to [console.cloud.google.com](https://console.cloud.google.com)
2. Create a new project (or select your existing one)
3. Enable the **YouTube Data API v3**
4. Go to **Credentials → Create Credentials → OAuth 2.0 Client ID**
5. Application type: **Desktop App**
6. Download the JSON — copy the `client_id` and `client_secret` into the config above

On first run, the MCP will open a browser window for the OAuth consent flow. Sign in with the YouTube channel account. The token is then saved for future sessions.

---

## Audience Designation — User Must Decide Before Publishing

Neviro targets children aged 8–12. YouTube requires content creators to accurately designate whether a video is **made for kids** (COPPA compliance). This has real consequences:

| Setting | Effect |
|---|---|
| **Made for kids: YES** | Comments disabled, personalised ads off, no notification bell, no playlists — but legally required if content is directed at children |
| **Made for kids: NO** | Full YouTube features active — only allowed if content is not primarily directed at children |

Before publishing, ask the user:
> *"Should this video be designated as 'Made for Kids' on YouTube? This is a legal requirement under COPPA if the content is primarily directed at children under 13. It affects comments, notifications, and ads. What would you like to set?"*

Record the user's decision. Never set this automatically — it is a legal designation.

---

## Publishing Sequence — Full Episode

Execute these steps in this exact order when the user triggers "proceed and publish":

### Step 1 — Pre-flight Check
1. Call the YouTube MCP with a lightweight authentication test (e.g. fetch channel info) to confirm the connection is live.
2. Confirm the authenticated account matches the user's Neviro channel.
3. Report the channel name and subscriber count back to the user so they can confirm it is the correct account.
4. **Wait for user to confirm the account before uploading anything.**

### Step 2 — Assemble the Full Metadata Package
Compile the complete upload payload from the approved Stage 10 package:

```
VIDEO UPLOAD PAYLOAD — FULL EPISODE

title:          [From approved upload package — max 100 chars]
description:    [Full description — see format below]
tags:           [All approved tags as array]
categoryId:     "27"  (Education)
privacyStatus:  "public"  (or "private"/"unlisted" if user requests scheduled release)
madeForKids:    [User's confirmed decision]
language:       "en"
thumbnail:      [Path to approved thumbnail image]
```

**Description format** — assemble in this exact order:

```
[2–3 sentence episode summary with key learning value]

🌍 In this episode, Neviro discovers: [one-line topic summary]

📚 What you'll learn:
• [Learning outcome 1]
• [Learning outcome 2]
• [Learning outcome 3]

⏱ CHAPTERS:
[All verified chapter timestamps — e.g. 0:00 The Big Question]

🔔 Subscribe to Neviro for a new discovery every week:
[Channel URL]

👍 Like this video if it blew your mind!
💬 Drop your answer in the comments — we read every one!

🔗 Sources & Credits:
[All research sources from the fact sheet]

━━━━━━━━━━━━━━━━━━━━━━
#Neviro #ScienceForKids #EducationalVideo #KidsLearning #NatureForKids
[+ all approved episode-specific hashtags]
━━━━━━━━━━━━━━━━━━━━━━

© Neviro | Big Questions. Bright Discoveries.
```

### Step 3 — Present Final Preview
Before uploading, display the **complete assembled metadata** in full — title, description (complete, not summarised), all tags, category, privacy setting, and audience designation.

State:
> *"Here is exactly what will be uploaded to YouTube. Please review everything carefully — once published, the video is live. Type 'confirmed — upload' to proceed."*

**Wait for the user to say "confirmed — upload" or equivalent.** Do not upload on the original "proceed and publish" trigger alone — this is a second confirmation gate specifically for the upload action.

### Step 4 — Upload the Video File
1. Call the YouTube MCP `videos.insert` method with the video file and full metadata payload.
2. Monitor upload progress and report percentage if the MCP provides it.
3. Do not proceed to the next step until the MCP confirms the upload is complete and returns a `videoId`.
4. Record the `videoId`.

### Step 5 — Upload the Thumbnail
1. Call the YouTube MCP `thumbnails.set` method with the approved thumbnail image and the `videoId` from Step 4.
2. Confirm the thumbnail was applied successfully.

### Step 6 — Confirm and Report
1. Retrieve the published video URL: `https://www.youtube.com/watch?v=[videoId]`
2. Report back to the user:

```
✅ FULL EPISODE PUBLISHED

Title:     [title]
Video ID:  [videoId]
URL:       https://www.youtube.com/watch?v=[videoId]
Thumbnail: Applied ✅
Privacy:   [status]
Made for kids: [setting]

The video is now live on the Neviro channel.
```

---

## Publishing Sequence — YouTube Short

After the full episode is confirmed published, immediately proceed to the Short.

### Step 7 — Assemble Short Metadata
Compile the Short upload payload from the approved Stage 11 package:

```
SHORT UPLOAD PAYLOAD

title:          [Short title — max 60 chars, must include #Shorts]
description:    [Short description — see format below]
tags:           ["Shorts", "Neviro", + episode-specific tags]
categoryId:     "27"  (Education)
privacyStatus:  "public"
madeForKids:    [Same decision as full episode]
language:       "en"
thumbnail:      [Path to approved Short thumbnail]
```

**Short description format:**

```
[1–2 sentence hook matching the Short's opening line]

Watch the full episode 👆: [full episode URL from Step 6]

🔔 Subscribe for weekly discoveries: [channel URL]

━━━━━━━━━━━━━━━━━━━━━━
#Shorts #Neviro #ScienceForKids #LearnOnYouTube #KidsEducation
[+ episode-specific hashtags]
━━━━━━━━━━━━━━━━━━━━━━
```

### Step 8 — Upload the Short
1. Call the YouTube MCP `videos.insert` method with the Short file and Short metadata.
2. Wait for confirmation and `videoId`.
3. Upload the Short thumbnail.
4. Confirm and report:

```
✅ YOUTUBE SHORT PUBLISHED

Title:    [Short title]
Video ID: [videoId]
URL:      https://www.youtube.com/shorts/[videoId]
Thumbnail: Applied ✅

The Short is now live and linked to the full episode.
```

---

## Full Publishing Completion Report

After both videos are confirmed live, produce this final summary:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
🌍 NEVIRO EPISODE PUBLISHED — COMPLETE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

FULL EPISODE
  Title:   [title]
  URL:     https://www.youtube.com/watch?v=[videoId]
  Status:  Live ✅

YOUTUBE SHORT
  Title:   [Short title]
  URL:     https://www.youtube.com/shorts/[videoId]
  Status:  Live ✅

METADATA
  Thumbnail:    Applied ✅
  Chapters:     Added ✅
  Hashtags:     [number] tags applied ✅
  Category:     Education ✅
  Audience:     [Made for kids setting] ✅
  Description:  Full with sources ✅

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Big Questions. Bright Discoveries. 🌍
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## Scheduled Publishing (Optional)

If the user wants to schedule the video instead of publishing immediately, they can say:
> *"Schedule for [date and time]"*

In this case:
- Set `privacyStatus` to `"private"` on upload
- Then call `videos.update` with `publishAt` set to the requested datetime in ISO 8601 format
- Confirm the scheduled publish time back to the user

---

## Rules — Non-Negotiable

- **Never publish without the double confirmation gate** (first: "proceed and publish", second: "confirmed — upload")
- **Never publish to the wrong account** — always confirm the channel name before uploading
- **Never auto-set the audience designation** — always ask the user and record their answer
- **Never claim success until the MCP returns a confirmed videoId**
- **Never retry a failed upload** without informing the user and getting approval to retry
- **If the MCP is not connected**, stop immediately and provide the setup instructions from the MCP Connection section above
- **If OAuth fails**, stop and guide the user through re-authentication — do not attempt workarounds

## Shared project context
Follow the root `CLAUDE.md` and relevant files in `brand/` and `production/`. If those files are not available in the current Claude context, state that limitation and request the relevant documents rather than assuming their contents.
