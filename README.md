# AI Trial User Activation Bot

An n8n workflow that automatically welcomes SaaS trial signups with a personalized AI-generated email, then sends a follow-up after 3 days if they go silent — all running on free, self-hosted tools (no paid AI APIs).

## Why this exists

SaaS startups lose ~70% of trial users to silence in the first week. Manually writing welcome and follow-up emails doesn't scale. This bot does it automatically:

1. New trial user fills your signup form (Google Form → Google Sheet)
2. Bot generates a personalized welcome email using a local LLM (Ollama / Llama 3.2)
3. Email is sent via Gmail
4. Sheet status updates to `Day 1 Sent`
5. Bot waits 3 days, then sends a warm "still here if you need help" follow-up
6. Status updates to `Day 3 Sent`

Zero API cost. Zero data sent to third-party AI providers. Full privacy — perfect for SaaS handling sensitive trial-user PII.

## Stack

- **n8n** (self-hosted, free) — workflow automation
- **Ollama + Llama 3.2** (local, free) — AI email generation
- **Google Sheets** — trial user database
- **Gmail** — email sending

## Workflow

```
Google Sheets Trigger (new row)
    -> HTTP Request (Ollama: generate Day 1 email)
        -> Gmail (send Day 1 email)
            -> Google Sheets (mark "Day 1 Sent")
                -> Wait (3 days)
                    -> HTTP Request1 (Ollama: generate Day 3 follow-up)
                        -> Gmail1 (send Day 3 email)
                            -> Google Sheets1 (mark "Day 3 Sent")
```

## Setup

### 1. Prerequisites

- n8n installed (`npm install -g n8n`)
- Ollama installed with `llama3.2` pulled (`ollama pull llama3.2`)
- A Google account with a Google Sheet for trial signups
- Gmail account for sending

### 2. Google Sheet structure

Create a sheet with these column headers:

| Timestamp | Full Name | Email Address | Company Name | Your Job Role | Email Status |
|-----------|-----------|---------------|--------------|---------------|--------------|

Connect a Google Form to populate it (or add rows manually for testing).

### 3. Import the workflow

1. Open n8n: `n8n start` then go to `http://localhost:5678`
2. Click **Workflows** > **Import from File**
3. Choose `workflow.json` from this repo
4. Replace `YOUR_SHEET_ID` and `YOUR_SHEET_GID` placeholders with your actual sheet's IDs (from the URL)
5. Connect credentials: Google Sheets OAuth2, Gmail OAuth2

### 4. Warm up Ollama

Before activating the workflow, warm the model so the first request doesn't time out:

```bash
curl http://127.0.0.1:11434/api/generate -d "{\"model\":\"llama3.2\",\"prompt\":\"hi\",\"stream\":false,\"keep_alive\":\"2h\"}"
```

The workflow body already includes `"keep_alive": "2h"` so subsequent runs stay fast.

### 5. Activate

Toggle the workflow active in n8n. New rows in your sheet will trigger the bot.

## Customization

- **Change the AI tone** — edit the prompt text inside the HTTP Request nodes
- **Different model** — replace `llama3.2` with any model you've pulled (e.g., `mistral`, `phi3`)
- **Change wait time** — edit the Wait node (`amount` and `unit`)
- **Add more steps** — chain another Wait + HTTP Request + Gmail for Day 7 / Day 14

## Notes

- Built and tested with n8n v1.97.1 and Ollama v0.x
- HTTP Request node timeout should be at least 60s — local LLM generation is slower than cloud APIs
- For high-volume use, consider running Ollama on a GPU machine

## License

MIT — use freely.
