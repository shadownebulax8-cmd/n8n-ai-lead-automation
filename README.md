# n8n + AI Lead Automation

An [n8n](https://n8n.io) workflow that captures new leads, uses AI to categorize and summarize them, saves them to Google Sheets, and sends an email alert with a suggested reply for you to review.

**Capture → AI analysis → Save → Alert.** No manual copy-paste.

---

## What it does

When a new lead arrives (from a website form or any tool that can send a webhook), the workflow:

1. **Receives** the lead's name, email and message through a webhook
2. **Analyzes** the message with Google Gemini: assigns a category, writes a one-sentence summary, and drafts a polite reply
3. **Cleans** the AI output and falls back safely if the response can't be read
4. **Saves** a new row to Google Sheets
5. **Emails** you the lead's details, the AI analysis and the suggested reply

> The AI only *drafts* a reply. Nothing is ever sent to your customer automatically. You review it first.

## Workflow

```mermaid
flowchart LR
    A[Webhook<br/>new lead] --> B[Edit Fields<br/>clean input]
    B --> C[Gemini<br/>category, summary, reply draft]
    C --> D[Code<br/>parse AI output]
    D --> E[Google Sheets<br/>append row]
    E --> F[Gmail<br/>alert email]
```

| Node | Purpose |
|---|---|
| **Webhook** | Receives `POST` requests at the path `/lead` |
| **Edit Fields** | Maps `name`, `email`, `message` and adds a timestamp |
| **Message a model** | Sends the lead message to Gemini and asks for JSON |
| **Code in JavaScript** | Parses the AI JSON, with a safe fallback if parsing fails |
| **Append row in sheet** | Adds the lead and AI results to Google Sheets |
| **Send a message** | Emails the alert (HTML) with the suggested reply |

## Example

**Incoming lead (sample data):**

```json
{
  "name": "Hira Khan",
  "email": "hira@example.com",
  "message": "I want an online store for my clothing brand"
}
```

**What the AI adds:**

| Field | Result |
|---|---|
| Category | `Website` |
| Summary | The lead is seeking a developer to create an e-commerce website for their clothing brand. |
| Reply draft | Thank you for reaching out! We would love to help you build a professional online store for your clothing brand. Do you already have a specific platform in mind, such as Shopify or WooCommerce, or would you like a recommendation? |

## Requirements

- An n8n instance (n8n Cloud, or self-hosted with Docker)
- A Google account with:
  - a Google Sheet (see columns below)
  - Google Sheets, Google Drive and Gmail APIs enabled, with an OAuth client
- A Google Gemini API key (from [Google AI Studio](https://aistudio.google.com))

## Setup

1. **Create the Google Sheet.** In row 1 of `Sheet1`, add these headers exactly:

   | A | B | C | D | E | F | G |
   |---|---|---|---|---|---|---|
   | Name | Email | Message | Date | Category | Summary | Reply Draft |

2. **Import the workflow.** In n8n: *Workflows → Import from file* and choose `lead-capture-ai-alert_clean.json`.
3. **Add credentials** (the file contains none):
   - Google Sheets (OAuth2)
   - Gmail (OAuth2)
   - Google Gemini (API key)
4. **Edit the placeholders:**
   - *Append row in sheet* → select your own spreadsheet and `Sheet1`
   - *Send a message* → replace `you@example.com` with your own email
   - *Message a model* → choose a current, stable Gemini Flash model
5. **Turn on retries** (recommended) on the Gemini, Google Sheets and Gmail nodes: *Settings → Retry On Fail*, 5 tries, 2000 ms wait.
6. **Publish** the workflow.

## Test it

Send a sample lead to the production webhook URL:

```bash
curl -X POST http://localhost:5678/webhook/lead \
  -H "Content-Type: application/json" \
  -d '{"name":"Sara Ahmed","email":"sara@example.com","message":"Need a chatbot for my clinic"}'
```

You should then see a new row in your sheet and an alert email in your inbox. A response of `Workflow was started` only means the request was accepted. Check the **Executions** tab to confirm the run finished successfully.

> While editing in n8n, use the **test** URL (`/webhook-test/lead`) and press *Listen for test event* first. After publishing, use the **production** URL (`/webhook/lead`).

## Customization ideas

- Change the categories in the prompt (for example `Sales | Support | Partnership | Other`)
- Add a CRM node (HubSpot, Pipedrive, Airtable) after Google Sheets
- Send a Slack or Telegram alert instead of, or as well as, email
- Add an approval step before any reply is sent to the customer
- Swap Gemini for another AI provider by replacing the AI node

## Built-in safeguards

- **AI drafts only.** No automatic replies to customers
- **Safe fallback.** If the AI output is unreadable, the lead is still saved (category `Other`)
- **Retries.** Recommended retry-on-fail settings for network hiccups
- **No secrets in the file.** Credentials live in your own n8n account

## Security notes

- The webhook in this example has **no authentication**, which is fine for a demo. For real use, enable *Header Auth* on the Webhook node and send the secret header from your form or backend.
- Treat lead messages as untrusted input. The prompt asks the AI only for classification, a summary and a draft, and a human reviews the draft.
- Never commit API keys, OAuth secrets or `.env` files to this repository.
- Before sharing your own exported workflow, check it for personal email addresses, sheet IDs and instance IDs.

## Limitations

- Free-tier Gemini keys have rate limits, so heavy lead volume may need a paid plan
- AI output can occasionally be wrong or oddly phrased, which is why replies are reviewed by a person
- Model names change over time. Pick a current stable model when you set it up

## Need something like this for your business?

I build n8n and Zapier automations, with or without an AI step, delivered with a setup guide and a screen recording.

**Fiverr gig:** `https://www.fiverr.com/s/NedK6RV`

---

*Sample names and data in this repository are test data.*
