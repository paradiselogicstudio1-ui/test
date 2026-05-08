# AI Marketing Pipeline for n8n

A fully automated, AI-powered marketing pipeline. You input only your **app name, idea, and description** — the pipeline generates everything else: brand copy, images, video, social posts, lead discovery, outreach, and SEO keywords.

---

## What It Does

| Phase | What Gets Generated |
|-------|-------------------|
| 1 — Brand Intelligence | Full description, tagline, value props, visual style, color palette |
| 2 — AI Images (DALL-E 3) | 9 platform-optimized images stored in Google Drive |
| 3 — AI Video (RunwayML) | 10-second promo video from hero image |
| 4 — Social Posts (GPT-4o) | Optimized posts for all 9 platforms simultaneously |
| 5 — Publishing | Auto-publishes to LinkedIn, X, Instagram, YouTube, Email, Telegram, WhatsApp, Reddit, Slack |
| 6 — Lead Discovery | Finds potential users from Twitter mentions and Reddit |
| 7 — Lead Outreach | AI-generated personalized outreach (non-spammy) |
| 8 — SEO & Ads | 70+ keywords, meta tags, ad copy, App Store descriptions |
| 9 — Summary Email | Full campaign report sent to your inbox |

---

## Setup

### Step 1: Create the Google Spreadsheet

1. Create a new Google Spreadsheet
2. Add these 8 tabs with exact names: `BrandProfile`, `ContentAssets`, `ContentQueue`, `Leads`, `SEOAndAds`, `Analytics`, `ErrorLog`, `ABTests`
3. Add the header rows from `google-sheets-schema.md` to row 1 of each tab
4. Copy the Spreadsheet ID from the URL: `https://docs.google.com/spreadsheets/d/**COPY_THIS_PART**/edit`

### Step 2: Create a Google Drive Folder

1. Create a folder in Google Drive called `Marketing Campaign Assets`
2. Copy the folder ID from its URL

### Step 3: Configure Credentials in n8n

Go to **Credentials** in n8n and add the following. The workflow references them by the names shown:

| Credential Name in n8n | Type | Notes |
|------------------------|------|-------|
| `OpenAI API Key` | HTTP Header Auth | Header name: `Authorization`, Value: `Bearer sk-your-key` |
| `Google Sheets OAuth2` | Google Sheets OAuth2 | Standard Google OAuth2 |
| `Google Drive OAuth2` | Google Drive OAuth2 | Standard Google OAuth2 |
| `Gmail OAuth2` | Gmail OAuth2 | Standard Google OAuth2 |
| `RunwayML API Key` | HTTP Header Auth | Header name: `Authorization`, Value: `Bearer your-key` |
| `LinkedIn OAuth2` | LinkedIn OAuth2 | Requires LinkedIn app with r_organization_social, w_organization_social scopes |
| `Twitter OAuth2` | Twitter OAuth2 | Requires Twitter Developer App with v2 access |
| `Twitter Bearer Token` | HTTP Header Auth | Header name: `Authorization`, Value: `Bearer your-bearer-token` |
| `YouTube OAuth2` | HTTP Header Auth | Google OAuth2 with YouTube Data API v3 enabled |
| `Telegram Bot Token` | Telegram API | Create bot via @BotFather |
| `Twilio Basic Auth` | HTTP Basic Auth | Username: TWILIO_SID, Password: TWILIO_AUTH_TOKEN |
| `Reddit OAuth2` | HTTP Header Auth | Reddit app OAuth2 bearer token |
| `Slack Bot Token` | Slack API | Bot token from Slack app settings |

### Step 4: Set Environment Variables

In n8n: **Settings → Environment Variables** (or in your `.env` file if self-hosted):

```env
# Required
GOOGLE_SHEETS_ID=your-spreadsheet-id
GOOGLE_DRIVE_FOLDER_ID=your-drive-folder-id

# Social Publishing
INSTAGRAM_ACCOUNT_ID=your-instagram-business-account-id
INSTAGRAM_ACCESS_TOKEN=your-instagram-graph-api-token
SLACK_CHANNEL_ID=C0123456789
TELEGRAM_CHANNEL_ID=-100123456789
REDDIT_SUBREDDIT=SideProject
WHATSAPP_FROM=+14155238886
WHATSAPP_TO=+1234567890

# Optional: Email subscriber list (comma-separated, leave empty to send only to admin)
EMAIL_LIST=
```

### Step 5: Import the Workflow

1. Open n8n
2. Click **Workflows → Import from File**
3. Select `workflows/marketing-pipeline.json`
4. The workflow will open — all credentials will show as unlinked
5. Click each node that has a credential error and select the matching credential you created in Step 3

### Step 6: Test the Pipeline

1. Click **Test Workflow** (the play button in the top right)
2. A form will appear — fill it in:
   - **App Name**: Your app name
   - **App Idea & Short Description**: 2-4 sentences describing your app
   - **Brand Tone**: professional / casual / witty
   - **Target Platforms**: select all platforms you want to post to
   - **Admin Email**: your email address for the campaign report
3. Click Submit and watch the pipeline run

### Step 7: Activate for Production

Once testing succeeds, click the **Active** toggle in the top right. The form will be live and anyone with the form URL can trigger a campaign run.

---

## Workflow Architecture

```
Form Trigger (1 input)
  └─ Phase 1: GPT-4o Brand Intelligence → Google Sheets BrandProfile
       └─ Phase 2: DALL-E 3 × 9 images → Google Drive + Sheets ContentAssets
            └─ Phase 3: RunwayML video → Google Drive + Sheets ContentAssets
                 └─ Phase 4: GPT-4o all platform posts → Sheets ContentQueue
                      └─ Phase 5: Publish to 9 platforms (Switch node)
                           └─ Phase 6: Lead Discovery (Twitter + Reddit)
                                └─ Phase 7: Lead Scoring + Outreach
                                     └─ Phase 8: SEO Package → Sheets SEOAndAds
                                          └─ Phase 9: HTML Summary → Admin Email
```

---

## Required API Access

| Service | Cost | Where to Get |
|---------|------|-------------|
| OpenAI API | Pay-per-use (~$1-3 per campaign run) | platform.openai.com |
| RunwayML | Pay-per-use (~$0.05/second) | dev.runwayml.com |
| Google Sheets API | Free | console.cloud.google.com |
| Google Drive API | Free | console.cloud.google.com |
| LinkedIn API | Free (requires app approval) | developer.linkedin.com |
| Twitter/X API | Free tier limited | developer.twitter.com |
| Instagram Graph API | Free (requires Business account) | developers.facebook.com |
| YouTube Data API v3 | Free (10,000 units/day quota) | console.cloud.google.com |
| Telegram Bot API | Free | t.me/BotFather |
| Twilio (WhatsApp) | Pay-per-message (~$0.005/msg) | twilio.com |
| Reddit API | Free | reddit.com/prefs/apps |
| Slack API | Free | api.slack.com/apps |

---

## Troubleshooting

**Images not uploading to Drive**: Check that the Google Drive credential has the correct folder ID in `GOOGLE_DRIVE_FOLDER_ID` and the OAuth2 scope includes `https://www.googleapis.com/auth/drive.file`.

**RunwayML video times out**: The pipeline gracefully skips video on timeout and continues. The campaign report will note this. Check your RunwayML API key and quota at dev.runwayml.com.

**Publishing fails on a platform**: Each publisher node has `Continue On Fail = true`. The error message will be written to the `ErrorMessage` column in the ContentQueue tab. The pipeline continues to the next platform.

**No leads discovered**: Lead discovery searches for mentions of your app name. If your app is brand new, there may be no mentions yet. The pipeline will still complete — the Leads tab will be empty.

**OpenAI rate limit errors**: If you're running multiple campaigns simultaneously, you may hit rate limits. The `Code - Parse Brand JSON` and other Code nodes have fallback values so the pipeline continues with defaults.

---

## Customization

- **Optimal posting times**: Edit the `Code - Schedule & Map Assets` node (node-028) to change posting schedules per platform
- **Image styles**: Edit `Code - Build DALL-E Prompts` (node-006) to change composition notes for each asset type
- **Post tone/length**: Edit the system prompt in `OpenAI - Generate All Posts` (node-026)
- **Lead minimum score**: Edit `Code - Filter & Score Leads` (node-057) — change `score < 40` threshold
- **Daily outreach limit**: Edit `GSheets - Read Pending Leads` (node-061) — change the `options.limit` value
