# Customer Feedback Intelligence

An AI-powered customer feedback automation workflow built with **n8n**, **Groq**, **Gmail**, and **Google Sheets**.

The workflow monitors incoming customer emails, analyzes the feedback with an LLM, classifies it, routes notifications to the relevant team, and records the results in Google Sheets.

## Workflow Overview

1. **Gmail Trigger** – Checks the inbox for incoming emails every minute.
2. **Settings** – Defines the Groq model, confidence threshold, team notification addresses, and classification instructions.
3. **Normalize Email** – Extracts the sender, subject, message body, received timestamp, and Gmail message/thread IDs.
4. **Duplicate Check** – Compares the Gmail message ID with the existing Google Sheets feedback log to avoid processing an email more than once.
5. **Groq AI Analysis** – Sends the email content to the Groq API for structured classification.
6. **Parse AI Output** – Validates the returned JSON, category, severity, confidence, and other fields. Invalid or failed AI responses are marked for manual review.
7. **Route by Category** – Routes bug reports, feature requests, complaints, and praise to the relevant team.
8. **Notifications** – Sends email alerts to Engineering, Product, Support, or the manual reviewer as appropriate.
9. **Google Sheets Logging** – Appends the analyzed feedback and processing details to the `Feedback Log` sheet.
10. **Error Notifications** – Notifies the administrator if an alert email or Google Sheets logging operation fails, or if AI classification fails.

## AI Classification

| Field | Values |
|---|---|
| Category | `bug_report`, `feature_request`, `complaint`, `praise`, `other` |
| Severity | `low`, `medium`, `high`, `critical` |
| Sentiment | `positive`, `neutral`, `negative`, `mixed` |
| Recommended team | `engineering`, `product`, `support`, `manual_review` |
| Confidence threshold | `0.75` |

Feedback with confidence below 0.75, unclear information, an unknown product, or other review conditions is flagged for manual review. Security-related concerns are also flagged for urgent review.

## Technology Stack

- **n8n** – Workflow automation
- **Groq API** – LLM-powered feedback analysis
- **OpenAI-compatible Chat Completions API** – API format used for the Groq request
- **Gmail** – Incoming email trigger and team notifications
- **Google Sheets** – Feedback storage and duplicate checking
- **JavaScript** – Parsing and validating the AI response inside an n8n Code node

## Repository Structure

```text
customer-feedback-intelligence/
├── workflow/
│   └── Customer Feedback Intelligence.json
├── screenshots/
│   └── workflow.png
├── README.md
├── .gitignore
└── LICENSE
```

Add your exported workflow JSON to the `workflow/` folder and your own workflow screenshot to `screenshots/`. If you do not have a screenshot, you can remove that folder from the repository structure.

## Setup and Installation

### Prerequisites

- An n8n instance (cloud-hosted or self-hosted)
- A Gmail account that can be connected to n8n
- A Google account and Google Sheets document
- A Groq API key

### Import the workflow

1. Open your n8n instance.
2. Create a new workflow or open the workflow menu.
3. Choose **Import from File**.
4. Select `workflow/Customer Feedback Intelligence.json`.
5. Open the imported nodes and configure the required credentials.

### Configure credentials

Create and connect these credentials in n8n:

- **Gmail OAuth2** – Used by the Gmail Trigger and Gmail notification nodes.
- **Google Sheets OAuth2** – Used to read and append feedback records.
- **Groq API** – Used by the HTTP Request node for AI analysis.

Do not upload API keys, OAuth tokens, passwords, or credential exports to GitHub.

### Configure workflow settings

Open the **Settings** node and replace the example team email addresses with addresses you control:

- `engineering_email`
- `product_email`
- `support_lead_email`
- `manual_review_email`
- `admin_email`

The workflow references a Google Sheets document and a worksheet named `Feedback Log`. Configure the Google Sheets nodes to use your own spreadsheet and ensure its header row contains the columns expected by the workflow, including timestamp, customer, subject, category, product, severity, AI summary, sentiment, confidence, manual review, recommended team, suggested action, processing status, Gmail message ID, and Gmail thread ID.

Review the model name and confidence threshold in the **Settings** node if you want to change them.

### Test and activate

1. Send test emails representing a bug report, feature request, complaint, and praise.
2. Confirm the correct team receives each notification.
3. Confirm each email is recorded in the `Feedback Log` sheet.
4. Test a vague or ambiguous email and confirm it is flagged for manual review.
5. Check the n8n execution history for errors.
6. Activate the workflow after testing.

## Important Notes

- The exported workflow is a template; it does not include your working OAuth/API credentials.
- You must connect your own accounts and configure your own spreadsheet and notification addresses.
- The workflow is exported as inactive. Activate it in n8n after configuration and testing.
- The Gmail Trigger is configured to poll every minute.
- Customer email content is external input. Keep access to inbox data and feedback logs restricted.
- Do not commit real customer emails or personal information to this public repository.

## License

This project is licensed under the MIT License. See the `LICENSE` file for details.
