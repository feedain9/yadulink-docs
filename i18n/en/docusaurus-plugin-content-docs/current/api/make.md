---
sidebar_position: 8
title: Use Yadulink in Make
description: Connect Yadulink to Make, start a scenario when someone answers you, add contacts and ask for LinkedIn actions.
---

# Use Yadulink in Make

With Make, your other tools add contacts to Yadulink and ask for LinkedIn actions. A scenario can also start as soon as someone accepts your invitation or answers you.

## Connect Yadulink to Make

1. In Yadulink, open **[Integrations > Make](https://app.yadulink.com/signin?next=/integrations/make)**.
2. Click **Install in Make**, choose your organization and confirm.
3. Go back to Yadulink, click **Create the key** and copy it. Yadulink shows it only once.
4. In Make, add a Yadulink module to a scenario, click **Create a connection** and paste the key.

Your Yadulink trial or subscription must be running. LinkedIn actions also need a connected LinkedIn account and [API credits](/api/credits-api/).

## What starts a scenario

| Module | The scenario starts when |
| --- | --- |
| **Watch accepted invitations** | A person accepts your invitation |
| **Watch received messages** | A person writes to you on LinkedIn |
| **Watch new contacts** | A contact is added to a list |
| **Watch contact status changes** | A contact moves to another status |
| **Watch finished actions** | An action asked with Make or the API is done, has failed or is canceled |

:::note
Contacts imported from LinkedIn or copied from another list do not start **Watch new contacts**.
:::

## What a scenario can do

| For | Modules |
| --- | --- |
| Your contacts | **Search contacts**, **Get a contact**, **Create or update a contact**, **Update a contact** |
| Your lists | **List contact lists**, **Create a contact list** |
| LinkedIn | **Send an invitation**, **Send a message**, **Visit a profile**, **Like a post**, **Comment on a post** |
| Follow an action | **Get an action**, **Cancel an action** |
| The rest of the API | **Make an API call**, with a path of the [endpoint reference](/api/endpoints/) |

Reading your contacts and lists is free. Adding a contact costs 1 credit, an invitation or a message 10 credits: [see all the costs](/api/credits-api/#what-consumes-credits).

## LinkedIn actions leave later

Yadulink spreads the actions over your sending hours and respects the limits of your LinkedIn account. The module answers at once, with the planned date in **Planned date**.

To go on once the action is done, create a second scenario that begins with **Watch finished actions**.

## Send a message

**Send a message** asks what to do if you have already written to this person: send the message in your conversation, or send nothing.

To answer a message you received, choose the person by **Conversation ID**, with the ID given by **Watch received messages**.

If the person writes to you before the message leaves, it is not sent.

## If Yadulink refuses a person

For example, you have already invited this person, or their LinkedIn profile is missing. The scenario continues all the same, and **Explanation** gives the reason. No credit is used.

- For **Create or update a contact**, **Skipped** is `true` and **Contact ID** is empty. Before **Get a contact** or **Update a contact**, add a filter: **Skipped** equal to `false`.
- For a LinkedIn action, **Status** is `skipped`. This also happens when **Contact ID** is empty: no filter is needed here.

To get an error instead, open the advanced settings of the module and change **If Yadulink refuses the action** or **If Yadulink refuses the contact**.

## Examples

### Invite the prospects of a spreadsheet

1. **Google Sheets**: the scenario starts at each new row, with a name and a LinkedIn profile.
2. **Create or update a contact**: choose the list, then map the name and the profile.
3. **Send an invitation**: choose the person by **Contact ID**, with the ID given by step 2.

A row without a LinkedIn profile is skipped, and the scenario continues with the next one.

### Tell your team about an answer

1. **Watch received messages**.
2. **Slack**: send **Sender name** and **Message** to a channel.

### Create a deal when an invitation is accepted

1. **Watch accepted invitations**.
2. Your CRM: create the deal with the name and the LinkedIn profile of the person.

## Frequent problems

| What you see | What to do |
| --- | --- |
| Make refuses the key | Create another one on the Make page of Yadulink and paste it in the connection |
| `[402]` | Your subscription is over, or you do not have enough credits left |
| `[403] Missing required scopes` | This key does not have all the rights. Use the one of the Make page of Yadulink |
| `[429]` | Too many requests at once, or no place left in the next 7 days for this action. The message says which |
| A contact is not added, without an error | Read **Explanation** in the result of the module. Often, the LinkedIn profile is missing or its address does not look like `linkedin.com/in/…` |
| A scenario no longer starts | Open **[Integrations > Webhooks](https://app.yadulink.com/integrations/webhooks)** in Yadulink. After 10 refusals in a row from Make, Yadulink stops sending and tells you by email. Turn the scenario back on in Make, then click **Reactivate** |

To stop everything, revoke the key in Yadulink: its scenarios no longer start and its planned actions are canceled.
