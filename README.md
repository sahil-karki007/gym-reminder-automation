# Gym Membership Reminder Automation

Sends a WhatsApp reminder 3 days before a gym plan expires.

## How it works
1. A member scans a QR code and fills a Google Form.
2. Google Sheets calculates the expiry date.
3. n8n checks the sheet every day at 6am.
4. Twilio sends a WhatsApp message.
5. The sheet marks the reminder as sent.
6. A dashboard shows member counts.

## Tools
Google Forms, Google Sheets, n8n, Twilio

## Screenshots
![Workflow](screenshots/workflow.png)
![Dashboard](screenshots/dashboard.png)
![WhatsApp message](screenshots/whatsapp.png)

## Limitations
Built on trial accounts. The message uses Twilio's sample
appointment template, not custom gym wording.

## What I learned
(Write 2 or 3 lines in your own words.)