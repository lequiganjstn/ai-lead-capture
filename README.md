# AI Lead Capture and Instant Reply

An n8n workflow that saves website-style inquiries, replies to the customer with an AI-written email, and alerts the business owner.

This is a portfolio demo for a fictional business, **Sunshine Dental Clinic**. All data shown is fake.

## Problem

Small businesses can lose customers when inquiries are missed or answered late.

## How it works

```mermaid
flowchart LR
  A[New inquiry form] --> B[Save lead to Google Sheets]
  B --> C[Write reply with Gemini]
  C --> D[Email the customer]
  D --> E[Alert the owner]
```

## Features

- Inquiry form built in n8n
- Every lead logged in Google Sheets before the AI step
- Personalized subject line and reply
- Backup message if the AI request fails
- Email alert with the lead's details

## Tools

n8n (self-hosted Community edition), Google Gemini API, Google Sheets API, Gmail SMTP.

## Screenshots

![Workflow](screenshots/workflow.png)
![Form](screenshots/form.png)
![Lead sheet](screenshots/sheet.png)
![Customer email](screenshots/inquiry-email.png)
![Owner email](screenshots/lead-email.png)

## Setup

1. Install Node.js 24, then run `npx n8n@2` and open `http://localhost:5678`.
2. Create a Google Sheet with a `Leads` tab and these headers: `Date`, `Name`, `Email`, `Phone`, `Service`, `Message`.
3. Enable the Google Sheets API, create a service account, and share the sheet with its email as Editor.
4. Create a Gemini API key and a Gmail app password.
5. In n8n, create a workflow and import `workflow/lead-capture.json`.
6. Add your own credentials to the Google Sheets, Gemini and Send Email nodes.
7. Replace the placeholder sheet URL and email addresses.
8. Set the workflow timezone to `Asia/Manila`, test it, then publish.

## Limitations

- Runs locally, so it works only while the computer and n8n are on.
- Free AI limits apply, and free-tier prompts may be used by Google to improve its products. Use fake data only.
- No spam protection. Add it before any public use.
