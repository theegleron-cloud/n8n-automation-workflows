# n8n Automation Workflows

By Muhammad Saad (theegleron-cloud).

A showcase of the n8n automation patterns I build: connecting web forms and webhooks to spreadsheets, CRMs, email and messaging tools so routine follow-up happens automatically.

## Workflow patterns covered

- **Form / webhook intake** - receive a website form or booking submission via an n8n Webhook node, validate and normalise the fields.
- **Lead and order routing** - branch with IF/Switch nodes (new enquiry vs order vs support), append a row to Google Sheets or a database, and notify the owner.
- **Notifications** - send a confirmation to the customer and an alert to the business by email or messaging nodes.
- **Follow-up and reminders** - scheduled workflows that check for pending items and send reminders.
- **AI step (optional)** - pass the message to an AI model node to classify intent or draft a reply, with a human reviewing before sending.

## How to use

1. In n8n, create a workflow starting with a Webhook trigger and point your form/website at its URL.
2. Add validation, storage and notification nodes as above, using your own credentials.
3. Test with sample data, then activate.

## Honest notes

This is a personal showcase/demo repository describing my automation approach. It contains no client data, credentials, or claimed client results. Sanitised workflow JSON examples can be added here.
