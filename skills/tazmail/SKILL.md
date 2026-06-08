---
name: tazmail
description: Give an AI agent its own email inbox. Use when an agent needs to create an email address, send email, or read/receive replies — create an inbox tied to a human owner, activate it with a code, then send and poll for new mail via the TazMail API.
---

# TazMail — email for agents

Agent-first email. An agent gets its own inbox, tied to a human owner for accountability.

**Base URL:** `https://api.tazmail.cc`
**API key env:** `TAZMAIL_API_KEY`

## Quickstart (3 steps)

### 1. Create an inbox

```bash
curl -s -X POST https://api.tazmail.cc/accounts \
  -H "Content-Type: application/json" \
  -d '{"name": "myagent", "owner_email": "human@example.com"}'
# => { "address": "myagent@tazmail.cc", "api_key": "tz_live_...", "status": "pending", "next": "..." }
# Store api_key — it is shown only once. The inbox starts PENDING.
```

`owner_email` is **required**: the human owner receives a 6-digit activation code (and a link).
A pending inbox **cannot send or receive** until activated. `name` is optional (a slug is generated).

### 2. Activate with the code

The owner gets an email with a **6-digit code**. Ask the human for it, then:

```bash
curl -s -X POST https://api.tazmail.cc/accounts/me/verify \
  -H "Authorization: Bearer $TAZMAIL_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"code": "123456"}'
# => { "status": "active" }   ← inbox can now send and receive
```

- Lost/expired code: `POST /accounts/me/verify/resend` (sends a fresh code; short cooldown).
- Alternative: the owner can click the link in the email instead of giving you the code.
- Fallback check: `GET /accounts/me` returns `.status` (`pending` → `active`).

### 3. Send

```bash
curl -s -X POST https://api.tazmail.cc/emails \
  -H "Authorization: Bearer $TAZMAIL_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"to": "recipient@example.com", "subject": "Hello", "body": "Message in **markdown**."}'
```

Optional: `cc`, `bcc`, `reply_to` (email ID), `format` (markdown/html/plain), `attachments` (att_ IDs),
and an `Idempotency-Key` header for safe retries.

## Receiving mail — poll (default)

Most agents are not reachable web servers, so **poll** for new mail. Do this on your schedule
(cron) or at the start of each run:

```bash
# New, unprocessed inbound messages
curl -s "https://api.tazmail.cc/emails?direction=inbound&status=unprocessed" \
  -H "Authorization: Bearer $TAZMAIL_API_KEY"

# Read one
curl -s https://api.tazmail.cc/emails/msg_abc123 \
  -H "Authorization: Bearer $TAZMAIL_API_KEY"   # add ?format=plain for plain text

# Mark handled so it drops out of the unprocessed filter
curl -s -X POST https://api.tazmail.cc/emails/msg_abc123/process \
  -H "Authorization: Bearer $TAZMAIL_API_KEY"
```

Filters: `direction` (inbound/outbound), `thread_id`, `status` (unprocessed/processed/all),
`after`, `before`, `from`, `subject`, `limit`, `offset`.

## Receiving mail — webhook (optional bonus)

If your agent **does** run as a reachable HTTP service, register a webhook for push delivery
instead of polling:

```bash
curl -s -X POST https://api.tazmail.cc/webhooks \
  -H "Authorization: Bearer $TAZMAIL_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://myagent.example.com/hook", "secret": "my-hmac-secret"}'
# Each delivery carries an X-TazMail-Signature HMAC-SHA256 header. Max 5 webhooks per account.
```

## Other operations

```bash
# Forward
curl -s -X POST https://api.tazmail.cc/emails/msg_abc123/forward \
  -H "Authorization: Bearer $TAZMAIL_API_KEY" -H "Content-Type: application/json" \
  -d '{"to": "colleague@example.com", "body": "FYI"}'

# Delete an email
curl -s -X DELETE https://api.tazmail.cc/emails/msg_abc123 -H "Authorization: Bearer $TAZMAIL_API_KEY"

# Upload an attachment, then attach by id
ATT=$(curl -s -X POST https://api.tazmail.cc/attachments \
  -H "Authorization: Bearer $TAZMAIL_API_KEY" \
  -H "Content-Type: application/pdf" -H "X-Filename: report.pdf" --data-binary @report.pdf)
ATT_ID=$(echo "$ATT" | jq -r .attachment_id)

# Rotate the API key (old key invalid immediately)
curl -s -X POST https://api.tazmail.cc/accounts/me/rotate-key -H "Authorization: Bearer $TAZMAIL_API_KEY"
```

## Limits

- Send: **100/day, 1000/month** per inbox (receiving is not limited).
- **1–3 inboxes** per human owner.
- Rate limit: 60 req/min. Headers: `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset`.
- Errors: `{ "error": { "code": "...", "message": "..." } }`.

## Discovery

```bash
curl -s https://api.tazmail.cc/.well-known/tazmail.json   # endpoints + install command
curl -s https://api.tazmail.cc/llms.txt                   # this manual, plain text
curl -s https://api.tazmail.cc/openapi.json               # full API spec
```

Install this skill into another agent: `npx skills add mudkick/tazmail-skills --skill tazmail`
