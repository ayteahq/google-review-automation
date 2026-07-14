# Google Review Auto-Reply

An n8n workflow that turns incoming Google reviews into ready-to-send reply drafts, delivered straight to the business owner's inbox.

Built for small local businesses (restaurants, salons, workshops) that don't have the time or the words to reply to every review — but know they should.

![Workflow](screenshots/workflow.png)

## The problem

Google Business Profiles reward businesses that respond to reviews. Most small business owners don't. Not out of laziness — writing a calm, professional reply to an angry 2-star review takes time and emotional distance, especially at the end of a long shift.

## What this does

1. **Receives** a new review via webhook (JSON payload with author, rating, text, date)
2. **Routes** it based on the star rating — negative reviews (≤3★) get a different treatment than positive ones
3. **Generates** a reply draft with Google Gemini, following strict tone rules: German, formal address, max 3 sentences, solution-oriented, no corporate filler
4. **Emails** the owner the original review plus the suggested reply, ready to copy, edit and post

The human stays in the loop. Nothing is auto-published to Google — the owner reviews and approves every reply. That's deliberate: AI-generated responses posted without review are a reputation risk, not a reputation fix.

![Result](screenshots/email_result.png)

## Stack

| Component | Choice | Why |
|---|---|---|
| Orchestration | n8n (self-hosted, Docker) | No vendor lock-in, runs on any VPS |
| LLM | Google Gemini (`gemini-3-flash-preview`) | Fast, cheap, strong German output |
| Transactional email | Brevo SMTP | Keeps the business mailbox out of the automation; 300 emails/day free |

## Setup

```bash
docker run -it --rm -p 5678:5678 -v n8n_data:/home/node/.n8n n8nio/n8n
```

Import `workflow.json` in the n8n editor, then configure two credentials:

- **Google Gemini** — API key from [Google AI Studio](https://aistudio.google.com)
- **SMTP** — any transactional mail provider (Brevo, SendGrid, Postmark)

Trigger a test:

```bash
curl -X POST http://localhost:5678/webhook-test/google-review \
  -H "Content-Type: application/json" \
  -d '{
    "author": "Max Mustermann",
    "rating": 2,
    "text": "Das Essen war kalt und der Service sehr langsam.",
    "date": "2026-07-13"
  }'
```

## Notes on the webhook

The workflow accepts reviews via HTTP POST. In a live deployment, the source can be:

- the Google Business Profile API (requires OAuth verification),
- a review-management platform that supports outbound webhooks, or
- a scheduled poller that checks for new reviews and forwards them.

The webhook interface keeps the workflow independent of any single source — swapping the trigger doesn't touch the rest of the logic.

## Design decisions worth explaining

**Why a separate SMTP provider instead of the business mailbox?** Mail providers increasingly enforce 2FA on mailboxes, which breaks plain SMTP authentication. Wiring an automation directly into a company inbox also means weakening its security to keep the automation alive — a bad trade. A dedicated transactional sender solves both.

**Why route by rating?** A 5-star review needs a short thank-you. A 2-star review needs acknowledgment, ownership and an invitation to return. Same pipeline, different prompt — and the branch makes that explicit rather than burying it in one overloaded prompt.

**Why draft instead of auto-post?** Because the owner knows things the model doesn't: whether the complaint is fair, whether this customer has been in before, whether the kitchen actually had a bad night. The model saves the blank-page problem; the human keeps the judgment.

## Adapting this

The prompt is the product. Change the business type, tone and language in the LLM node and the same workflow serves a hair salon in Ulm or a hotel in Antalya. The rest of the pipeline stays untouched.

---

Built by [AY-TEA](https://ay-tea.de) — IT services from Ulm, Germany.
