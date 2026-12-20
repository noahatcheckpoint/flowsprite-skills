---
name: change-data-capture-integration-design
description: "Use when an external system must follow Salesforce record changes through change events and you need a subscriber design covering what to publish, replay position, duplicates, ordering, gap and overflow events, and sandbox failure tests."
license: MIT
metadata:
  title: "Change Data Capture Subscriber Design"
  category: "devops-release"
  author: "flowsprite"
  summary: "Decide which objects and fields to publish through Change Data Capture, design a subscriber that handles replay, gaps and ordering, and test failure cases."
  tags: "change data capture, events, integration, replay, subscribers"
  version: "1.0"
  updated: "2026-12-20"
---
# Change Data Capture Subscriber Design

## When to use

- An external system needs to mirror or react to Salesforce record changes and the team plans to subscribe to change events.
- An existing subscriber lost changes after a restart or outage and nobody can say which records are stale.
- You must decide which objects and fields really need to be published before enabling anything.
- A reviewer asks what happens when the subscriber receives the same event twice, or receives a gap or overflow event.
- You need a failure test plan to run in a sandbox before go-live.

For bulk loads or one-time migrations, use a data load skill. This skill covers continuous, event-driven sync.

## What you need

Collect these before designing. When an item is missing, keep going and record the gap in the output.

1. **The business need:** what the downstream system does with a change, and how stale it may become before it hurts.
2. **Candidate objects and fields:** the records the consumer cares about and the fields it actually reads.
3. **The subscriber platform:** where it runs, how it authenticates (for example OAuth with a dedicated integration user), and where it can persist state.
4. **Volume expectations:** typical and peak change rates, including data loads, batch jobs and automation that update many records at once.
5. **Downstream behavior:** whether the target can upsert by an external identifier, and whether it can reject or reorder writes.
6. **A sandbox:** one where you may stop the subscriber on purpose and generate changes.
7. **Access:** permission to enable change events for an object in Setup and to view the integration user's permissions.

## Process

**1. Decide what to publish.** Start from the consumer's needs, not from the object list. For each object, write one sentence on why the downstream system needs its changes. Drop objects that only support reporting and can be pulled on a schedule. Enabling an object publishes changes to its fields, so for a narrow need on a wide object, keep the consumer's field list explicit and filter in the subscriber. Mark fields that hold sensitive data and confirm the integration user and the target are allowed to receive them. Check the integration user's object and field access directly; do not assume everything arrives.

**2. Learn the event shape.** A change event carries a header with the entity name, the change type (create, update, delete, undelete, plus gap and overflow types), the record IDs, the list of changed fields, a commit timestamp, a commit number and a transaction key. On an update, only the changed fields carry values, so the subscriber must never treat a missing field as cleared. Write down which header fields the subscriber reads and trusts.

**3. Define the replay contract.** Every event has a replay ID. Decide and document:

- Where the last successfully processed replay ID is stored, and that the store is durable and outside the subscriber's memory.
- That the position is saved only after the downstream write succeeds, never before.
- What the subscriber requests on startup: the stored position when one exists, and a deliberate choice (latest or earliest retained) when none exists.
- That change events are retained for a limited window of 72 hours, so a stored position outside the window cannot be replayed. Define the recovery path for that case: a full re-sync of the affected objects by query.

**4. Make processing idempotent.** Assume an event can be delivered repeatedly, for example after a reconnect or a crash between the write and the position save. Design each write so that repeating it is harmless:

- Upsert by record ID or an external identifier instead of blindly inserting.
- Apply field values as absolute values, not as increments.
- Keep a record of recently processed replay IDs or transaction keys when the target cannot absorb duplicates.
- Treat a delete for a record that is already gone as a success.

**5. Handle ordering.** Events for one record arrive in commit order, but a subscriber that processes in parallel can break that order. Partition work by record ID so changes to one record stay in sequence. Use the commit timestamp and commit number to ignore an event older than the state already applied. Do not depend on ordering across different objects; if the target needs a parent before a child, design for retry or for a placeholder record.

**6. Handle gap and overflow events.** A gap event means the platform could not produce the full change, and an overflow event means a transaction produced too many changes to deliver individually. In both cases the event content is not trustworthy. The rule: take the record IDs from the header, query the current state of those records through the API, and overwrite the target with that state. For an overflow on an object, plan a re-query of the affected set, scoped by entity name and time window. Log every gap and overflow so the team sees how often they occur.

**7. Plan error handling.** Separate failures into groups:

- Transient, such as the target being unavailable: retry with backoff and do not advance the position.
- Permanent for one event, such as bad data: write it to a dead-letter store with its replay ID and continue.
- Authentication or limit failures: stop, alert, and resume from the stored position.

Never skip forward silently. Define how far behind the subscriber may fall before someone is alerted, and watch the org's event delivery allocations.

**8. Test the failure cases in a sandbox.** Run these on purpose and record each result:

1. Stop the subscriber, change a set of records, restart, and confirm every change lands once in effect.
2. Kill the subscriber between the downstream write and the position save, and confirm the replayed event creates no duplicate.
3. Start with a stored position outside the retention window and confirm the full re-sync path works.
4. Update a large set of records in one transaction and confirm overflow handling re-queries correctly.
5. Force a gap, or simulate one in a test harness, and confirm the re-query path runs.
6. Make the target fail for a period and confirm the retries, the dead-letter store and the alert.
7. Change a field the consumer does not read and confirm it is ignored cleanly.

**9. Document the contract.** Keep a one-page record of these decisions with the code so the next person can operate the subscriber without guessing.

## Output format

```
Subscriber: [name, owner, runtime, integration user]
Business need and tolerated staleness: [text]

Published objects
- [object]: [why needed, fields consumed, sensitive fields, access confirmed]

Event handling
- Header fields used: [list]
- Replay position: [storage, save rule, startup rule, retention recovery]
- Idempotency: [write method, duplicate guard]
- Ordering: [partition key, stale-event rule]
- Gap and overflow: [re-query rule, scope, logging]
- Errors: [transient / permanent / stop-and-alert actions]

Failure tests
- [scenario]: [expected result, actual result, pass / fail / not run]

Open risks
- [item, impact, owner]
```

## Quality checklist

- Every published object has a written reason and a field list.
- The replay position is stored durably and saved only after a successful downstream write.
- A stored position outside the retention window has a defined recovery.
- Repeating an event leaves the target unchanged.
- Updates apply only the fields present in the changed field list.
- Gap and overflow events trigger a re-query instead of using the event content.
- Failed events are never dropped without a record.
- The integration user's access was checked against the fields the consumer needs.
- Every failure test has a recorded result from a sandbox run.

## Common mistakes

- **Saving the position first.** A crash then loses an event permanently. Save only after the write succeeds.
- **Treating missing fields as null.** Update events carry only changed fields. Applying blanks erases good data in the target.
- **Ignoring gap events.** The subscriber looks healthy while the target drifts. Re-query the records named in the header.
- **Assuming exactly-once delivery.** Reconnects and restarts repeat events. Make writes safe to repeat.
- **Publishing everything.** Extra objects add volume and exposure with no consumer. Publish what is needed.
- **No plan for long outages.** Once the retention window passes, replay is impossible. Prepare the full re-sync before you need it.
- **Testing only the happy path.** Outages and bulk transactions are where subscribers fail. Run the failure list in a sandbox.
- **Processing one record's events in parallel.** Changes then land out of order. Partition by record ID.

## Example prompts

- "We want to push Account and Contact changes to our billing system. Which fields should we publish and how should the subscriber track its position?"
- "Our subscriber was down for a weekend and the target is out of sync. Design the recovery and the permanent fix."
- "Review this subscriber design for duplicate handling, gap events and ordering."
- "Write the sandbox test plan for forcing an outage and a bulk update against our change event consumer."
- "Document the subscriber contract for the on-call team, including what to do when the stored position is too old."
