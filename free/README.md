# Lead2Min FREE — Instant lead acknowledgement for n8n (FR/EN)

Every form lead gets a polite reply in their language (French or English) within seconds, even at night. Free, no AI key, no Google Sheet.

## Setup (5 minutes)
1. Import `lead2min-free-instant-ack.json` in n8n (Workflows → Import from file).
2. Node **Build reply (edit me)**: edit the 4 values on the first line (business, your name, from-email, booking link).
3. Node **Email the lead**: add SMTP credentials (or replace it with a Gmail node).
4. Send your form as POST JSON `{ "name", "email", "message" }` to `…/webhook/lead-ack` (French keys `nom`, `demande` also work). Invalid emails get a 400 response and no email.
5. Activate.

Language is guessed from the message (common French words or accents → French, otherwise English).

## Want more?
The paid Lead2Min AI Lead Follow-up Pack adds: personal AI replies that answer the actual question, lead score 1–10, Google Sheet log, Telegram hot-lead alerts, and automatic follow-ups after 24 h and 72 h.

Licence: free to use in your own business and for clients. Please don't resell the file as-is.
