# InboxPilot — Intelligent Email Triage Demo

InboxPilot is a responsive, interactive front-end demonstration of an n8n email automation workflow. It shows how incoming messages can be classified, summarized, prioritized, and routed to Telegram for attention.

> **Demo notice:** The inbox messages and AI analysis shown in this static website are sample/demo data. The website does not independently connect to Gmail, Gemini, or Telegram. Real processing is performed by your configured n8n workflow.

## Features

- **Inbox explorer:** Browse example work, finance, personal, and newsletter emails.
- **Priority filters:** Focus on urgent emails or messages with meeting details.
- **Email inspector:** View sender, subject, and message content.
- **AI-style analysis panel:** Explore category, urgency, reason, summary, deadlines, action requirement, meeting detection, and suggested reply.
- **Custom email simulator:** Paste an email and run a local illustrative classifier.
- **JSON export:** Copy the selected analysis as structured JSON.
- **Optional n8n webhook test:** Configure your own HTTPS webhook URL and send the selected sample payload.
- **Responsive UI:** Works on desktop and mobile.

## Workflow architecture

The connected path represented in the demo is:

```text
Gmail Trigger (poll every minute)
        |
        v
Basic LLM Chain + Google Gemini
        |
        v
JavaScript: parse and normalize structured output
        |
        v
IF: high/medium urgency OR meeting detected
        |
        v
Telegram: send notification
```

The supplied n8n export also includes a Webhook node, but it is not connected in the exported workflow connections. The website's optional webhook tester is a separate manual test utility.

## Expected analysis fields

The example output uses this JSON shape:

```json
{
  "category": "Work",
  "urgency": "high",
  "urgency_reason": "A deadline or operational issue needs attention.",
  "summary": "A concise summary of the email.",
  "deadlines": [
    {
      "date": "2026-12-06",
      "task": "Send the requested update"
    }
  ],
  "action_required": true,
  "suggested_reply": "Thanks for the update. I will follow up shortly.",
  "is_meeting": false,
  "meeting_title": "",
  "meeting_datetime": ""
}
```

## Run locally

No package installation or build step is required.

1. Clone this repository.
2. Open `index.html` in a browser.

```bash
git clone https://github.com/bhakti456/inboxpilot-demo.git
cd inboxpilot-demo
```

You can also serve the folder with any static web server, for example:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Connect your n8n webhook (optional)

1. In n8n, create or identify a Webhook node and activate the workflow.
2. Copy its HTTPS production webhook URL.
3. Open InboxPilot and paste the URL into **Connect your live n8n webhook**.
4. Select an email and click **Send selected email**.
5. Check the n8n execution history for the incoming request.

The browser sends a JSON POST containing a demo source label, selected email details, and the illustrative analysis object. Configure authentication and CORS on your n8n deployment as needed. Do not place API keys, Gmail credentials, Telegram bot tokens, or other secrets in client-side code.

## Deployment

This is a static site and can be deployed to Vercel, Netlify, GitHub Pages, or any static hosting provider. For Vercel, use the repository as the Git source and leave the framework preset as **Other** (or use static-site auto-detection); no build command is needed and the output directory is the repository root.

## Project structure

```text
inboxpilot-demo/
├── index.html   # Complete responsive demo application
├── README.md    # Project documentation
└── .gitignore   # Common local/editor artifacts
```

## Limitations and security

- The local custom-email classifier is a simple illustrative heuristic, not a live Gemini call.
- Demo counters and example messages are static illustrative values.
- Real Gmail polling, LLM processing, decision logic, and Telegram delivery must be configured and executed in n8n.
- The webhook URL is stored in the current browser's local storage. Treat it as sensitive if it contains a secret token; prefer authenticated endpoints and avoid embedding secrets in URLs.
- Never expose service credentials in this static frontend.

## License

No license has been specified yet. Add a license file before redistributing the project if you want to grant reuse permissions.
