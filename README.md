# google-flow-social-scheduler

An Antigravity skill for turning **Google Flow** (`flow.google.com`) projects into scheduled, platform-tailored social media posts.

## What It Does
1. Inventories all projects in Google Flow without modifying or deleting anything.
2. Presents clickable project links in **batches of 10** for Accept/Reject approval.
3. Inspects and downloads approved media at full resolution.
4. Drafts tailored captions, hashtags, SEO metadata, and alt text.
5. Schedules across:
   - **Meta Business Suite** (Facebook & Instagram Feed + Stories)
   - **Pinterest Business** (Scheduled Pins with board, topics, and alt text)
   - **Google Business Profile** (Verified listing Update + CTA + Schedule)
   - **YouTube Posts** (Image post on the matching business channel + Schedule)
6. Verifies every scheduled item in Planner / Scheduled Pins and reports any protected-page manual upload steps cleanly.

## Files
- `SKILL.md` — Main Antigravity skill instructions and workflow.
- `references/caption-templates.md` — Platform-specific caption, hashtag, SEO, and alt-text templates.

## Install in Antigravity
Copy this folder into either:
- **Workspace skill:** `<your-project>/.agents/skills/google-flow-social-scheduler/`
- **Global skill:** `~/.gemini/config/skills/google-flow-social-scheduler/`

Restart or start a new conversation in Antigravity and ask it to schedule your Google Flow content.
