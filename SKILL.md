---
name: google-flow-social-scheduler
description: >-
  Use this skill when the user wants to review Google Flow (flow.google.com)
  projects in batches of 10, approve or reject content, generate tailored
  captions and hashtags, and schedule posts across Meta Business Suite
  (Facebook & Instagram Feed + Stories), Pinterest Business, Google Business
  Profile, and YouTube Posts.
---

# Google Flow Social Scheduler

End-to-end runbook for taking media from **Google Flow** (`https://flow.google.com`), running batch user approvals, crafting platform-specific captions/hashtags, and scheduling across social platforms through the browser.

## Safety & Brand Rules

1. **Never enter credentials or bypass logins/restrictions.** When a site requires authentication, pause and ask the user to sign in directly in the browser pane.
2. **Never bypass protected-page file-upload blocks.** If automated `setInputFiles` is blocked on Google Business Profile or YouTube, keep the drafted tab open, share the exact local file path, and ask the user to attach the image and submit.
3. **Verify the active brand account on every platform before drafting.** Users may manage multiple brands or personal accounts (e.g., product store vs. unrelated channel). Stop and confirm if accounts are ambiguous or don't match the asset.
4. **Keep drafts non-destructive.** Never delete, edit, or regenerate items in Google Flow. Never publish live without user confirmation.

## Workflow

### Step 1: Inventory Google Flow Projects
1. Open `https://flow.google.com` in the browser. Pause for sign-in if needed.
2. On the **Projects** dashboard, collect every project's title, direct URL (`https://flow.google.com/project/<uuid>`), and whether it has a thumbnail or appears to be an empty draft.
3. Do not open dozens of projects at once unless the user asks—start by listing the project inventory clearly.

### Step 2: Review in Batches of 10
1. Present clickable project links in batches of 10 (e.g., Batch 1: 1–10, Batch 2: 11–20), flagging empty/no-thumbnail drafts.
2. Wait for the user's **Accept / Reject** reply for each batch before modifying or moving on. Do not hijack the browser tab while the user clicks links to preview projects.
3. Track every decision across batches.

### Step 3: Inspect & Download Selected Media
1. Open the user's selected project or shared media link (`https://flow.google.com/shared/...`).
2. Read visible metadata (prompt, model, aspect ratio, ingredient thumbnail) and visually inspect the image or video frame.
3. Note any subtle AI sparkle watermark and aspect ratio (e.g., `9:16` vertical fits Stories, Reels, and Pinterest natively; Instagram Feed crops to `4:5`–`1.91:1`).
4. Click **Download** to save the full-resolution asset locally and record its exact filename and path.

### Step 4: Draft Platform-Specific Copy
1. Ask/confirm the active platform list (default lineup: **Instagram, Facebook, Pinterest, Google Business Profile, YouTube**; skip any platform the user removes).
2. Confirm the target schedule date/time (with timezone) and optional CTA details (brand name, phone/WhatsApp, website, price).
3. Use [caption-templates.md](./references/caption-templates.md) to tailor captions, hashtags, SEO fields, and alt text for each platform.

### Step 5: Schedule Across Platforms

#### Meta Business Suite (`https://business.facebook.com`)
1. Stage the downloaded media into `uploads/` and confirm the **Business Portfolio**, **Facebook Page**, and **Instagram account** match the brand.
2. Open **Create post**, select both Facebook + Instagram, upload the media, toggle **Customize post for Facebook and Instagram**, paste each platform's caption, and add **Alt text**.
3. Turn on **Set date and time** and set the target date/time. Note any `9:16` auto-crop notice on Instagram Feed.
4. **Pause before clicking `Schedule`** so the user can confirm accounts, caption, crop, and time.
5. After user confirmation, click **Schedule**, dismiss any boost upsell, and open **Planner** (`content_calendar`) to verify both Feed posts appear—and check whether a Facebook Story was scheduled automatically.
6. Open **Create story**:
   - Select **only Instagram** if Facebook Story is already scheduled; otherwise select **both** Facebook and Instagram.
   - Re-stage/upload the full-bleed `9:16` image, schedule for the same date/time, and reload **Planner** to verify all scheduled items.

#### Pinterest Business (`https://www.pinterest.com` / `pin-creation-tool/`)
1. Verify the signed-in Pinterest account matches the brand.
2. Upload the media, fill in **Title**, **Description**, **Tagged topics**, and **Alt text**.
3. Choose an existing matching board or create a clean public board (e.g., `Designer Lace & Saree Borders`).
4. Enable **Publish at a later date**, select the target date/time (using Pinterest's 30-minute increments), click **Schedule**, and verify under **Scheduled Pins**.

#### Google Business Profile (`https://business.google.com`)
1. Check all listed profiles—select the **Verified** listing matching the brand (flag any duplicate listings as a side note).
2. Open **Add post → Update**, enter the update text, pick the CTA button (e.g., `Call now` if phone is already linked; never invent a URL/phone), and enable **Schedule this post** for the target date/time.
3. Attempt to upload the media. If the browser tool blocks upload on Google's protected page, keep the tab open with text, CTA, and schedule filled, and ask the user to click **Select images and videos** and then **Post**.

#### YouTube Posts (`https://studio.youtube.com` → Create → Create post)
1. Check **Switch account** and switch to the matching business channel.
2. Confirm the **Posts** tab (and **Schedule** dropdown) is enabled.
3. Click **Image**, fill in the post text (include an engagement question and concise hashtags).
4. Attempt to upload the media. If blocked by the browser tool, leave the tab open and ask the user to click **select from your computer**, then use the **`▼` Action menu → Schedule post** to set the date/time and click **Schedule**.

### Step 6: Validate & Report
Present a final summary table showing every platform, exact account/channel name, status (**Scheduled & verified**, **Drafted — awaiting manual image attach**, or **Skipped**), exact local file path for any manual attach step, and the next batch of 10 Google Flow projects.
