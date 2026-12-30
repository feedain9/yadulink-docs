---
sidebar_position: 5
title: Actions and jobs
description: Run LinkedIn actions through the Yadulink API, understand asynchronous jobs, safety budgets, statuses and credit refunds.
---

# Actions and jobs

Sensitive LinkedIn actions do not run as plain synchronous requests. Each one becomes a job, and Yadulink gives it a date: your LinkedIn account is protected, duplicates are avoided, and the credits are refunded when an action cannot go through.

## Why jobs?

An action needs a job when it:

- touches LinkedIn;
- can take time;
- must respect a safety budget;
- may be rescheduled;
- must reserve credits, then commit or refund them.

Profile visits, likes, comments, connection requests and messages all qualify.

## Available operations

| Operation | Description | Required scope | Cost |
| --- | --- | --- | ---: |
| `profile_visit` | Visit a LinkedIn profile | `profiles:write` | 2 credits |
| `post_like` | Like a LinkedIn post | `posts:write` | 2 credits |
| `post_comment` | Comment on a LinkedIn post | `posts:write` | 8 credits |
| `send_connection_request` | Send a connection request | `connections:write` | 10 credits |
| `send_message` | Message an eligible contact | `messages:write` | 10 credits |

Creating any job also requires `jobs:write`.

## Read the available actions

```bash
curl https://app.yadulink.com/api/v1/actions \
  -H "Authorization: Bearer yd_your_api_key"
```

This endpoint returns the available operations, the required scope, the unit cost and the current safety budget state.

## Accepted targets

For a profile action, give at least one target identifier:

| Field | Use |
| --- | --- |
| `lead_id` | Yadulink lead id |
| `profile_id` | Internal profile id when available |
| `provider_id` | LinkedIn provider id when available |
| `public_identifier` | LinkedIn public identifier |
| `profile_url` | LinkedIn profile URL |
| `linkedin_url` | Accepted alias for the profile URL |

Use `lead_id` whenever you can. It is the most stable identifier in Yadulink.

## Create a job

Endpoint:

```text
POST /actions/{operation}/jobs
```

### Profile visit

```bash
curl https://app.yadulink.com/api/v1/actions/profile_visit/jobs \
  -X POST \
  -H "Authorization: Bearer yd_your_api_key" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: profile-visit-lead-123" \
  -d '{
    "lead_id": 123
  }'
```

### Connection request

```bash
curl https://app.yadulink.com/api/v1/actions/send_connection_request/jobs \
  -X POST \
  -H "Authorization: Bearer yd_your_api_key" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: connection-request-lead-123" \
  -d '{
    "lead_id": 123,
    "note": "Hi Ada, your work on analytical engines caught my eye."
  }'
```

### Message

```bash
curl https://app.yadulink.com/api/v1/actions/send_message/jobs \
  -X POST \
  -H "Authorization: Bearer yd_your_api_key" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: send-message-lead-123-step-1" \
  -d '{
    "lead_id": 123,
    "message": "Hi Ada, reaching out because your work looks close to what our customers do."
  }'
```

### Post like

```bash
curl https://app.yadulink.com/api/v1/actions/post_like/jobs \
  -X POST \
  -H "Authorization: Bearer yd_your_api_key" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: post-like-urn-123" \
  -d '{
    "post_id": "urn:li:activity:123"
  }'
```

### Post comment

```bash
curl https://app.yadulink.com/api/v1/actions/post_comment/jobs \
  -X POST \
  -H "Authorization: Bearer yd_your_api_key" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: post-comment-urn-123" \
  -d '{
    "post_id": "urn:li:activity:123",
    "comment": "Really interesting, thanks for sharing."
  }'
```

## When the action leaves

An action does not leave at once. Yadulink gives it a date that respects your sending hours, a gap between two actions, and the limits of your LinkedIn account. These limits are shared with your sequences. Twenty connection requests asked at once therefore leave one after the other, over the day or over several days.

The `202` response gives this date:

```json
{
  "success": true,
  "data": {
    "job": {
      "id": "149dc5ba-a9e5-4122-86b4-0ee7af587f07",
      "status": "queued",
      "operation": "send_connection_request"
    },
    "execution": {
      "mode": "planned",
      "planned_for": "2027-01-13T07:00:37+00:00",
      "planned_for_local": "2027-01-13 08:00",
      "time_zone": "Europe/Paris",
      "reason": "sending_hours_closed",
      "explanation": "Yadulink only sends during the sending hours of this account. They are 08:00 to 21:00 (Europe/Paris), every day."
    }
  }
}
```

`reason` tells what makes the action wait:

| Value | Meaning |
| --- | --- |
| `sending_hours_closed` | Your sending hours are over |
| `previous_action_too_recent` | The previous action has just left |
| `behind_planned_actions` | Other actions of the same kind go first |
| `daily_pace_reached` | The number per day chosen in your settings is reached |
| `daily_limit_reached` | The daily limit is reached |
| `weekly_limit_reached` | The weekly limit is reached |
| `linkedin_refused_invitations` | LinkedIn refused several invitations today |

Yadulink looks for a place in the next 7 days. When there is none left, the API answers `action_queue_full`: nothing is planned and no credit is used.

## When a person cannot be contacted

A person you have already invited, already written to or excluded from your contacts, or who has no LinkedIn profile, is refused. By default, the API returns an error:

| Code | Meaning |
| --- | --- |
| `send_connection_request_already_done` | You have already invited this person, or they have already invited you |
| `send_message_already_done` | You have already written to this person |
| `action_already_planned` | The same action is already planned |
| `person_excluded` | You excluded this person from your contacts |
| `person_opted_out` | This person asked not to be contacted any more |
| `profile_target_required` | The address of their LinkedIn profile is missing or is not the right one |

In a workflow, an error often stops everything else. Add `"if_refused": "skip"` to get a `200` response instead, with the same code in `reason`:

```json
{
  "success": true,
  "data": {
    "job": null,
    "execution": {
      "mode": "skipped",
      "status": "skipped",
      "reason": "action_already_planned",
      "explanation": "The same action is already planned, so nothing new was created."
    }
  }
}
```

Either way, nothing is created, no credit is used and the idempotency key stays free: complete the contact, then send the same request again.

## Write to a person you have already contacted

`send_message` is made for a first message. To go on with a conversation, add `"if_contacted": "reply"`: the message leaves in the existing conversation. You can also name the conversation with `chat_id`, without naming the person.

If the person writes to you before the message leaves, it is not sent: the job becomes `failed` with the code `conversation_moved_on`, and the credits are refunded.

## The credit cycle

When you create a job:

1. Yadulink checks the scope and looks for a date.
2. Yadulink checks that the available balance covers the cost.
3. Yadulink reserves the credits.
4. The job is queued.
5. If the job succeeds, the reserved credits are committed.
6. If the job fails for good or is canceled, the reserved credits are refunded.

`available` drops as soon as the reservation is made. `reserved` stays up until the job finishes.

## Job statuses

| Status | Meaning | Credits |
| --- | --- | --- |
| `queued` | Waiting to run | Reserved |
| `running` | Running | Reserved |
| `completed` | Action finished | Committed |
| `failed` | Failed for good | Refunded if reserved |
| `canceled` | Canceled | Refunded where possible |

## Read a job

```bash
curl https://app.yadulink.com/api/v1/jobs/job_123 \
  -H "Authorization: Bearer yd_your_api_key"
```

The response carries, among others:

- `status`;
- `operation`;
- `result` when available;
- `error` if the job failed;
- `planned_for`, the date the action leaves;
- `credits.reserved`, `credits.committed`, `credits.refunded`.

## Cancel a job

```bash
curl https://app.yadulink.com/api/v1/jobs/job_123/cancel \
  -X POST \
  -H "Authorization: Bearer yd_your_api_key" \
  -H "Idempotency-Key: cancel-job-123"
```

A cancellation refunds the credits if the action has not left yet.

## Safety budgets

Safety budgets are separate from credits. They keep an n8n workflow or a script from running too many LinkedIn actions.

| Operation | Daily limit | Weekly limit | Minimum interval |
| --- | ---: | ---: | ---: |
| `profile_visit` | 80 | None | 120 s |
| `post_like` | 80 | None | 60 s |
| `post_comment` | 80 | None | 90 s |
| `send_connection_request` | 60 | 200 | 90 s |
| `send_message` | 80 | None | 60 s |

An action asked beyond a limit is not refused: Yadulink plans it for later.

## If the action cannot leave on its date

If LinkedIn is disconnected or your key is suspended, the action waits and its credits stay reserved. It leaves once the problem is solved.

If nothing has changed 3 days after its date, it stops: the job becomes `failed` and the credits are refunded. This is immediate when LinkedIn refuses the action.

Revoking the key cancels at once the actions it had asked for.

## Good practice

- Always send an idempotency key when creating a job.
- Test with a single lead first.
- Do not make your workflow wait: an action can leave the next day.
- For what comes next, use the `job.completed`, `job.failed` and `job.canceled` webhooks rather than polling.
- Do not run several workflows that contact the same lead at the same time.
