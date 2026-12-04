# Social Automations Backend System Design

## Description

Here we have a design for backend system. This backend system is responsible for automations on social media platforms. Specifically Instagram and Facebook, since they have the following ways of communicating and interaction: comments and DMs.

The general example scenario is the following:

1. Social platform user makes comment with some keywords in it, or even pattern.
2. Automation replies to that comment.
3. After that automation sends DM to that user, waiting for reply.
4. User replies with the message containing expected pattern (email, for example)
5. Automation recognizes expected pattern, does something to it (stores in DB), then replies to user in DM with another message.

In this design I already presume that we have `connected_account` records where clients of our backend platform store encrypted access tokens (and additional columns) for their social platforms in a safe way.

## System Design parts

![Architecture diagram](architecture.png)

Actors: Social platforms, Backend service, PostgreSQL DB, Sweeper.

Social platform users are users of Instagram, Facebook, and others.

Clients are users of our own backend and automations.

### Social platforms:

Instagram, Facebook, and more as abstractions.

### Backend service

In my own diagram it's Node.js service (for example NestJS).

1. Webhook endpoint: listens, validates and saves inbound events.
2. Event router: receives inbound event from after webhook endpoint, decides to start/continue automation.
3. Run engine: processes automation runs. Initially creates records in table `runs` or conditionally updates its `stepIndex` column (if automation is not complete yet, being in progress). Inserts record into `outbound_actions`.
4. Sender: finds `outbound_actions` record with status `PENDING`, passes this record data to Platform connector. Has extra logic with rate limiting and retries. If Platform connector responds with some error - Senders tells Run engine that something went wrong. After retries are over, Sender sends error signal to Run engine. Run engine then invalidates the automation run or does something else.
5. Platform connector: specific implementation for each social platform. Capabilities may vary. The only purpose is to make API calls to social platforms and send result back to Sender.

### PostgreSQL DB

- `contacts`: social platform users who send comments or DMs.
- `connected_account`: client account on specific social platform. It may have encrypted access token and additional columns for it like `token_expiration_date` (Instagram has 60 days for token life), for the client to access social platform API via connecter.
- `inbound_events`: everything that social platform sent to our backend service. Deduplication, Router reads from it, and has journal purpose.
- `automation_versions`: `trigger` JSON (keywords, post ids), `steps` JSON, `version`.
- `automations`: how clients see them. Have `currentVersion`, `accountId` (belong to specific connected_account), `status` active/paused for control over it.
- `runs`: created based on automations. Has `automationVersionId`, `contactId` + `inboundEventId` for whom this automation runs and because of what event, `context` JSON containing received information from social platform user during automation run, `waitDeadline`, `repromptCount`.
- `outbound_actions`: journal for API calls that we send via Platform connector. Contains what we send, run it belongs to, step value, attempts counter, status.

##### Atomations JSON format

Example scenario would look like this:

```
{
  "trigger": { "type": "comment_keyword", "keywords": ["pricing"], "posts": "any" },
  "steps": [
    { "type": "reply_to_comment", "text": "Sent you a DM!" },
    { "type": "send_message", "text": "What is your email address?" },
    { "type": "wait_for_reply", "expect": "email", "saveAs": "email",
      "timeoutHours": 24, "maxReprompts": 2, "repromptText": "…" },
    { "type": "send_message", "text": "Here is the link: …" }
  ]
}
```

### Sweeper

Either separate service or a part of Backend service.

It does 2 things:

- Expires `runs` records which are outdated by expiration datetime.
- Renews `outbound_actions` which are stuck at "sending" status for some reason.

## Execution model

Execution model best shown on the interactive visualization here: https://liringlas.github.io/social-platform-automations-system-design/flow.html

## Reasoning behind system design

This repo has `architecture.excalidaraw` file schema. To view it as is you should load it on https://excalidraw.com/ website. However, it's static schema.

We also have `flow.html` file, generated from Excalidraw schema by AI agent. Flow file has scenarios and animations for best visual explanation.

Live version: https://liringlas.github.io/social-platform-automations-system-design/flow.html

The source of truth in the backend automation system is PostgreSQL DB only.

The solution for this system design was developed by pairing with AI agent, after first describing my own vision for backend service system design, then figuring out details together.

The loop was: I propose idea, me and AI agent discuss it, iterate, accept, then repeat.

### Reliability

We keep only 1 active automation per social platform user.

For outbound actions we have SENDING status in case if Sender logic dies in the middle of sending. Sweeper then clears it back to PENDING (in case of DM) or mark as SKIPPED for comment. This scenario described in `flow.html` apart from other ones.

### Concurrency

For inbound events we store unique event keys. That way we prevent duplicating automations.

For the case when 2 processes try to take the same table row, we use `FOR UPDATE SKIP LOCKED` SQL. It locks matching rows for the current transaction while skipping any rows already locked by other transactions.

Every change of a run is a conditional `UPDATE` for `runs` record if status `WAITING`.

If another process has already moved the run, the statement changes zero rows, and the process that came second does nothing. The typical race is a user's reply arriving at the same moment the Sweeper expires the wait. Both try to move the run out of `WAITING`, only one succeeds, and either outcome is acceptable. The same check covers a result reported twice: the second report finds the run already on another step.

## Other considerations

I considered Redis or RabbitMQ as a message queue engine, but decided to just use Postgres as a single version of truth.

That said, Redis or RabbitMQ can be added later.

Redis would be additional dependency in the project which should be handled properly: it adds second storage engine and data in it should be durable, not to be lost between service restarts. It can be also used later if we need cache for rate limit per account.
