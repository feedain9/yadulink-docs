---
sidebar_position: 6
title: Webhooks
description: Get every LinkedIn reply, every new connection and every lead in your tool. Events, payloads, HMAC signature, retries and replay.
---

# Webhooks

Webhooks let Yadulink push an event to your tool when something happens: a LinkedIn reply, a new connection, a lead added, a status change or the end of a job.

They are useful to:

- tell your team or your CRM about every LinkedIn reply;
- start an n8n workflow, a Zap or a Make scenario;
- receive a job result without polling;
- audit Yadulink events in an external system.

## Available events

| Event | When it is sent |
| --- | --- |
| `message.received` | Someone writes to you on LinkedIn |
| `connection.accepted` | Someone joins your network, after your invitation or theirs |
| `lead.created` | A lead is added to a list, except in a bulk import |
| `lead.status_changed` | A lead's status changes |
| `job.completed` | An API job succeeds |
| `job.failed` | An API job fails for good |
| `job.canceled` | An API job is canceled |
| `test` | Test event |

Good to know:

- A message is sent as soon as Yadulink receives it. Your own messages, ads and deleted messages trigger nothing.
- A new connection can arrive several hours later: LinkedIn does not tell us right away.

## Create a webhook

The API key needs the `webhooks:manage` scope. To receive `message.received`, it also needs `messages:read`. The address starts with `https://`.

The webhook follows the key that created it: it stops for good when you delete the key, and sends nothing while the key is suspended or expired.

```bash
curl https://app.yadulink.com/api/v1/webhooks \
  -X POST \
  -H "Authorization: Bearer yd_your_api_key" \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://example.com/yadulink/webhook",
    "events": ["message.received", "connection.accepted"],
    "description": "Production CRM webhook"
  }'
```

Typical response:

```json
{
  "success": true,
  "message": "Webhook created successfully",
  "data": {
    "id": 456,
    "url": "https://example.com/yadulink/webhook",
    "events": ["message.received", "connection.accepted"],
    "active": true,
    "secret": "64 hexadecimal characters"
  }
}
```

:::warning
The signing secret is shown only once. Keep it like a password: never expose it in a browser or a log.
:::

## The payload you receive

Every event has the same envelope. Only `data` changes. Example for a LinkedIn reply:

```json
{
  "id": "evt_4d7e5526b7ee50dcbc6947364d0e45e3",
  "event": "message.received",
  "api_version": "v1",
  "schema_version": "2026-05-11",
  "created_at": "2026-12-29T20:09:12.368712+00:00",
  "timestamp": "2026-12-29T20:09:12.368712+00:00",
  "delivery": {
    "id": 123,
    "attempt": 1,
    "max_attempts": 5,
    "webhook_id": 456
  },
  "account": {
    "user_id": 789,
    "email": "user@example.com"
  },
  "data": {
    "message": {
      "id": 4821,
      "type": "received",
      "content": "Hi, your offer sounds interesting. Can we talk on Thursday?",
      "sender_name": "Claire Martin",
      "sender_linkedin_url": "https://www.linkedin.com/in/claire-martin",
      "chat_id": "conversation-1",
      "is_group": false,
      "has_attachments": false,
      "received_at": "2026-12-29T20:09:12.334008+00:00"
    },
    "lead": {
      "id": 48213,
      "full_name": "Claire Martin",
      "link": "https://www.linkedin.com/in/claire-martin",
      "status": "Interested",
      "list_id": 512
    }
  }
}
```

The identifiers that matter:

| Field | Use |
| --- | --- |
| `id` | Stable identifier of the business event |
| `delivery.id` | Identifier of the delivery attempt |
| `delivery.attempt` | Attempt number |
| `api_version` | API version that produced the event |
| `schema_version` | Payload schema version |

When Yadulink retries a delivery, `id` stays the same. Use it to deduplicate on your side.

### What `data` holds for each event

| Event | Content of `data` |
| --- | --- |
| `message.received` | `message`: the text, the person and their profile, as above; `lead` |
| `connection.accepted` | `contact`, `accepted_at` and `lead` |
| `lead.created` | `lead` and `list_id` |
| `lead.status_changed` | `lead`, `old_status` and `new_status` |
| `job.completed`, `job.failed`, `job.canceled` | The job, as in [`GET /jobs/{job_id}`](/api/actions-et-jobs/): `id`, `operation`, `status`, `result`, `error`, `credits`… |

With a message or a new connection, `lead` is the person in your Yadulink lists, with every field of the “status change” example. It is `null` when the person is in none of them.

To find the person in your CRM, use `lead.link`: the address that comes with a message often holds an internal LinkedIn identifier.

A new connection, in none of your lists:

```json
{
  "contact": {
    "full_name": "Claire Martin",
    "linkedin_url": "https://www.linkedin.com/in/claire-martin",
    "public_identifier": "claire-martin",
    "profile_picture_url": "https://..."
  },
  "accepted_at": "2026-12-29T18:40:00+00:00",
  "lead": null
}
```

A status change:

```json
{
  "lead": {
    "id": 48213,
    "full_name": "Claire Martin",
    "first_name": "Claire",
    "last_name": "Martin",
    "position": "Head of Sales",
    "company_name": "Acme Studio",
    "location": "Lyon, France",
    "link": "https://www.linkedin.com/in/claire-martin",
    "status": "Interested",
    "list_id": 512,
    "created_at": "2026-12-29T09:30:00+00:00"
  },
  "old_status": "To contact",
  "new_status": "Interested"
}
```

The `email` and `phone` fields of a lead are present but always empty.

## Headers sent

Yadulink adds useful headers:

```http
X-Yadulink-Event: job.completed
X-Yadulink-Event-Id: evt_xxx
X-Yadulink-Webhook-Id: 456
X-Yadulink-Delivery-Id: 123
X-Yadulink-Delivery-Attempt: 1
X-Yadulink-Api-Version: v1
X-Yadulink-Schema-Version: 2026-05-11
X-Yadulink-Signature: t=...,v1=...
```

## Verify the signature

Yadulink signs the exact request body with HMAC-SHA256.

Header:

```http
X-Yadulink-Signature: t=timestamp,v1=signature
```

Signed payload:

```text
timestamp.raw_json_payload
```

Node.js example:

```js
import crypto from "node:crypto";

function verifyYadulinkSignature({ rawBody, signatureHeader, secret }) {
  const parts = Object.fromEntries(
    signatureHeader.split(",").map((part) => part.split("="))
  );

  const timestamp = parts.t;
  const signature = parts.v1;

  if (!timestamp || !signature) {
    return false;
  }

  const signedPayload = `${timestamp}.${rawBody}`;
  const expected = crypto
    .createHmac("sha256", secret)
    .update(signedPayload)
    .digest("hex");

  const received = Buffer.from(signature);
  const computed = Buffer.from(expected);
  return received.length === computed.length && crypto.timingSafeEqual(received, computed);
}
```

Python example:

```python
import hashlib
import hmac


def verify_yadulink_signature(raw_body: bytes, signature_header: str, secret: str) -> bool:
    parts = dict(part.split("=", 1) for part in signature_header.split(",") if "=" in part)
    signed_payload = parts.get("t", "").encode() + b"." + raw_body
    expected = hmac.new(secret.encode(), signed_payload, hashlib.sha256).hexdigest()
    return hmac.compare_digest(expected, parts.get("v1", ""))
```

:::warning
Verify the signature against the raw body, before JSON parsing. If your framework rewrites the body first, the signature will no longer match.
:::

To refuse an old request sent again by someone else, also compare `t` with the current time: a few minutes of difference are enough.

## Retries

Your tool has 30 seconds to answer with a `2xx` code. Yadulink automatically retries temporary failures:

- timeout;
- network error;
- HTTP `408`;
- HTTP `409`;
- HTTP `425`;
- HTTP `429`;
- HTTP `5xx`.

Yadulink does not retry errors it treats as unrecoverable:

- HTTP `400`;
- HTTP `401`;
- HTTP `403`;
- HTTP `404`;
- HTTP `410`.

A redirect is a failure too: give the final address.

Yadulink tries 5 times in all, after 1, 2, 4 then 8 minutes.

## Webhook health

Read the state:

```bash
curl https://app.yadulink.com/api/v1/webhooks/health \
  -H "Authorization: Bearer yd_your_api_key"
```

The payload lists the endpoints to look at, the failure counters and the latest failed deliveries.

After 10 failures in a row, Yadulink disables the endpoint to stop a failure loop, and tells you by email. A successful delivery resets the counter.

The [Webhooks](https://app.yadulink.com/integrations/webhooks) page of Yadulink shows the reason and lets you bring it back.

To bring it back with the API:

```bash
curl https://app.yadulink.com/api/v1/webhooks/456/activate \
  -X POST \
  -H "Authorization: Bearer yd_your_api_key"
```

## Test a webhook

```bash
curl https://app.yadulink.com/api/v1/webhooks/456/test \
  -X POST \
  -H "Authorization: Bearer yd_your_api_key"
```

Yadulink sends a `test` event. It checks that your address answers, without a sample message or lead.

## Replay a delivery

1. List the deliveries:

```bash
curl https://app.yadulink.com/api/v1/webhooks/456/deliveries \
  -H "Authorization: Bearer yd_your_api_key"
```

2. Replay a specific attempt:

```bash
curl https://app.yadulink.com/api/v1/webhooks/456/deliveries/123/replay \
  -X POST \
  -H "Authorization: Bearer yd_your_api_key"
```

A replay keeps the same business event `id`, so your deduplication still holds.

## n8n, Zapier and Make

No code to write. In Make, the Yadulink app creates and deletes the webhook for you. Elsewhere, give Yadulink the address created by the Webhook node of n8n or by Webhooks by Zapier. Our guides show every step:

- [Yadulink in n8n](https://yadulink.com/en/integrations/n8n), with workflows to import;
- [Yadulink in Zapier](https://yadulink.com/en/integrations/zapier);
- [Yadulink in Make](/api/make/).
