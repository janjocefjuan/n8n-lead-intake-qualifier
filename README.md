# Lead Intake Qualifier (n8n)

An AI-assisted lead intake workflow built in n8n. A lead submits a form, the workflow qualifies it by budget, an AI writes a short sales summary, the lead is saved to Airtable, and the sales team gets a Telegram alert.

Portfolio project. Designed for a small sales team and tested end to end with fake leads. No real customer data is used.

## The scenario

A small sales team gets leads through a web form. Someone has to read each one, check if the budget is worth a call, and write a note for the team. That takes time, and leads can slip through when the inbox gets busy.

This workflow does the first pass automatically and makes sure no lead is ever dropped.

## How it works

1. A lead submits an n8n form.
2. An IF node checks the budget. 10,000 or more is "qualified".
3. For qualified leads, Google Gemini writes a 2 to 3 sentence summary for the sales team.
4. The lead and the summary are saved to Airtable.
5. A Telegram message alerts the team with the company, budget and summary.
6. Leads under 10,000 are saved to Airtable as "not qualified". No AI call, no alert.
7. If the AI step fails, the lead is still saved with a "summary failed" note, and an alert is sent.

## Design decisions

- **Budget check is a plain rule, not AI.** It is exact, free and gives the same answer every time. AI is used only for the summary, where language understanding actually helps.
- **Budget is a number field.** Compared as text, "5000" would rank above "15000". As a number, the check is correct.
- **A failed AI step never loses a lead.** The error output saves the lead and sends an alert, so a person can follow up.
- **Secrets stay in n8n credentials.** The exported workflow file contains no API keys or tokens.
- **The prompt tells the AI to use only the details given.** This keeps it from inventing facts in the summary.

## Tools

n8n, Google Gemini, Airtable, Telegram

## Demo

[Watch the 2 to 3 minute demo]((https://www.loom.com/share/7deb64245c6d4fb68f314fd9a767ff09))

## Setup

1. Import `lead-intake-qualifier.json` into n8n.
2. Connect your own credentials for Gemini, Airtable and Telegram. The file does not include any.
3. In Airtable, create a base called `Lead Base` with a table called `Lead Contacts`. Columns: First Name, Last Name, Email, Phone, Company, Budget (number), Notes (long text), Qualification (single line text), Message (long text), Contacted on (date). Use plain fields, not Airtable AI fields, because n8n cannot write to those.
4. In the Telegram node, add your own Chat ID.
5. Test the form with a budget of 15000, then with 5000.

## What I solved while building it

- Airtable returned a 403 error because my token was missing a permission. Adding the right scope fixed it.
- Airtable AI fields cannot be written to from outside, so I switched those columns to plain fields.
- I tested the failure path with a deliberately broken API key to confirm leads are still saved.

## Limits

- Built and tested on an n8n Cloud trial with fake leads, not a production system.
- It does not email leads. Email handling is in my Email Assistant project.
