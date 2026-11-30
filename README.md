# n8n-lead-intake-qualifier
# Lead Intake Qualifier (n8n)

A small AI automation I built in n8n. A new lead fills in a form, the workflow checks the budget, an AI writes a short summary for the sales team, the lead is saved in Airtable, and I get a Telegram message.

All data in this project is fake test data.

## The problem it solves

When leads come in, someone has to read each one, decide if the budget is big enough, and write a note for sales. That is slow, and a lead can get lost if nobody checks. This workflow does the first pass automatically. It never drops a lead, even when the AI step fails.

## How it works

1. A lead submits the form (n8n Form Trigger).
2. An IF node checks the budget. 10,000 or more is "qualified".
3. For qualified leads, Google Gemini writes a 2 to 3 sentence summary.
4. The lead and the summary are saved to Airtable.
5. A Telegram message tells me about the new qualified lead.
6. Leads below 10,000 are saved to Airtable as "not qualified". No AI summary and no message.
7. If the AI step fails, the lead is still saved with the note "AI summary failed", and I get a Telegram alert.

## Tools

- n8n (workflow)
- Google Gemini (AI summary, free tier)
- Airtable (lead database)
- Telegram bot (notifications)

## Demo

[Watch the 2 to 3 minute demo on Loom](https://www.loom.com/share/0c62f2d995a148e1b8dd2c6aceabd2af)

## How to set it up

1. Import `lead-intake-qualifier.json` into n8n.
2. The file does not contain any keys. Connect your own credentials for Gemini, Airtable and Telegram.
3. In Airtable, create a base called `Lead Base` with a table called `Lead Contacts`. Columns: First Name, Last Name, Email, Phone, Company, Budget (number), Notes (long text), Qualification (single line text), Message (long text), Contacted on (date). Do not use Airtable AI fields for Qualification or Message, because n8n cannot write into them.
4. In the Telegram node, add your own Chat ID.
5. Test the form with a budget of 15000 and again with 5000.

## What I learned

- A workflow is a trigger, an AI step and actions, with data passed from one step to the next.
- Text and numbers are not the same. Budget has to be a number, or the IF check can give the wrong answer.
- A 403 error from Airtable meant my token was missing a permission, not that I typed something wrong.
- Airtable AI fields cannot be written to by another tool, so I used plain fields.
- A good workflow plans for failure. If the AI step breaks, the lead is still saved and I get an alert.
- API keys go in n8n credentials, never in the workflow file.

## Limits

- This is a learning project, not a production system.
- It was built on an n8n Cloud free trial and tested with fake leads.
- It does not send emails to leads. That comes in my next project.
