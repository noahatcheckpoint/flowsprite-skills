---
name: scheduled-flow-batch-sizing-review
description: "Use when a scheduled flow is about to go to production, or fails, times out or hits lock errors on production volumes. It guides counting matching records, tightening entry filters, load testing, failure alerting and a safe rerun step."
license: MIT
metadata:
  title: "Scheduled Flow Volume and Batch Sizing Review"
  category: "flows-automation"
  author: "flowsprite"
  summary: "Check a scheduled flow against realistic record volumes, choose entry filters, and confirm it finishes without hitting limits or locking records."
  tags: "scheduled flow, volume, limits, record locking, testing"
  version: "1.0"
  updated: "2026-12-19"
---
# Scheduled Flow Volume and Batch Sizing Review

## When to use

- A new or changed scheduled flow is about to move to production and nobody has counted the records it will touch.
- A scheduled flow worked in a small sandbox but fails, times out or only partly finishes overnight.
- Users or integrations report "unable to lock row" errors during the hours the flow runs.
- The start criteria were written loosely, such as "all open cases", and the matching set keeps growing.
- You need a documented rerun step so a failed run can be repeated without duplicating work.

## What you need

Ask for these first. If something is missing, say which checks could not be done.

1. **The flow:** an export of the flow, a picture of the canvas, or a written list of the elements in order.
2. **Schedule and start criteria:** object, frequency, start time and the filter conditions on the start element.
3. **Production volume:** the count of records matching the criteria today and the expected growth. A report or a SOQL COUNT query gives this number.
4. **Overlapping activity:** integrations, data loads, other scheduled jobs, batch Apex and user activity touching the same objects at the same time.
5. **Other automation:** record-triggered flows, Apex triggers and validation rules that fire when this flow saves records.
6. **A test environment:** a full or Partial Copy sandbox, or a Developer Pro sandbox with a loaded test set. Note the data storage available.
7. **Ownership:** who receives failure alerts and who may approve a rerun.

## Process

### 1. Count the real population

- Take the start criteria exactly as written and count matching records in production with a report or a SOQL count. Do not estimate from the sandbox.
- Record the count for a normal night and for the worst case, such as the first run after a backlog has built up.
- A scheduled flow with no filter on the start element processes every record of the object.
- Check whether the criteria use selective fields. Indexed fields such as record type, owner, dates and lookups narrow a query best. Use Query Plan in the Developer Console to see whether a query would use an index.

### 2. Tighten the entry filters

- Add a date window, a status condition or a "not yet processed" condition so a record qualifies once and not every night. A date or status field that the flow itself changes is a natural stop.
- Put the filters on the start element rather than in a Decision as the first step, because start filters limit what is queried at all.
- Exclude records that should never qualify: inactive owners, test data and records in a closed state.
- Add a flag field only when the entry criteria cannot express "already handled", and write down why.

### 3. Split work when the count is large

- If the matching set is too large for one comfortable run, split it by criteria: record type, region, owner group or a date band. Create one scheduled flow per slice, or run one flow on rotating criteria.
- Stagger start times so slices do not overlap each other or known heavy jobs.
- For very large or complex work, consider batch Apex. It processes records in batches of 200 by default and lets you choose the scope size.
- Scheduled flow interviews run in batches, and each batch is a transaction with its own governor limits. Synchronous limits include 100 SOQL queries, 150 DML statements and 10 seconds of CPU time per transaction, so any per-record query or update in the flow multiplies quickly.

### 4. Review the flow for bulk safety

- Confirm that no data element sits inside a Loop. Build a collection with Assignment elements and run one data element after the loop.
- Make lookups return only the fields the flow uses.
- Confirm that subflows and invocable Apex are bulk-safe.
- Update only records whose values actually change.

### 5. Plan for record locking

- Identify what else writes to the same records, or to their parents, during the run. Updating many child records under one parent can lock the parent row, for example many contacts under one account.
- Move the run away from integration windows and data loads, or filter so the flow skips records likely to be busy.
- Group work so records with the same parent are handled together instead of interleaved.
- Look for automation that updates a parent when a child changes, such as roll-up logic. Each child update then writes to the parent and invites lock contention.
- Decide how lock errors are handled. The next scheduled run should pick up what failed, which the entry criteria from step 2 allow.

### 6. Load test in a sandbox

- Load a test set close to the production count from step 1. Include records that qualify, records that do not, and records with blank fields.
- Use a full or Partial Copy sandbox where possible. In a small sandbox, state the volume you could load and what remains unproven.
- Run the flow, then open the debug logs and the flow interview details for the run.
- Record the highest use of SOQL queries, DML statements, CPU time and heap size in any one transaction.
- Run a second test in which an integration or data load updates the same records while the flow runs, and look for lock errors.
- Test as the context the flow runs in. Scheduled flows run as the Automated Process user unless configured otherwise, so confirm that context can see and update the records.

### 7. Add failure alerting

- Give every data element and action a fault connector.
- Have the fault path record the failure somewhere searchable, such as a custom log object holding the flow name, record ID and error message, and notify a named owner.
- Confirm where flow error emails are sent in Process Automation Settings and that the recipient reads them.
- Add a morning check for a run that never started or ended early, for example a report on records that still qualify.

### 8. Write the rerun procedure

- State whether the flow is safe to run twice. It is safe when the entry criteria exclude records already handled.
- Describe how to rerun: start it for a bounded set of records, or wait for the next schedule.
- List what to check before rerunning: the cause of the failure, which records were committed, and whether a partial commit happened.
- List what must not be done, such as running two copies at once, or changing the criteria without a new count.
- Name the person who approves a manual rerun.

## Output format

```
Flow: [name], [object], [schedule]
Verdict: Ready / Ready after fixes / Not ready

Volume
- Matching records today: [count] (how counted)
- Expected worst case: [count]
- Planned slices: [none, or list with criteria and start times]

Findings (highest risk first)
1. [Severity: blocker, major, minor] [Area]
   What: [defect, naming the element]
   Why it matters: [failure and when]
   Fix: [specific change]

Load test
- Test volume and environment: [details]
- Peak limit use observed: [queries, DML, CPU, heap]
- Lock errors seen: [yes or no, details]

Alerting: [fault path, recipient, morning check]
Rerun procedure: [steps, safe or not, approver]
Not reviewed: [skipped checks and missing input]
```

## Quality checklist

- The production count is stated with the method used to get it.
- Start criteria exclude records that were already handled.
- No data element sits inside a loop.
- Overlapping jobs and integrations are listed with their times.
- Peak limit use from a real run is recorded, or its absence is stated.
- Every data element and action has a fault connector that records the error.
- The rerun procedure says whether a second run is safe.
- A named person receives the alerts.
- Limits of the test environment are listed under "Not reviewed".

## Common mistakes

- **Testing with a handful of records.** A run of ten records proves the logic only. Limit and lock problems appear at production volume.
- **Counting once and forgetting growth.** Plan for the worst night, not only today's count.
- **Leaving the start filter open.** Without a stop condition, the same records qualify every night.
- **Running during integrations.** Overlap on the same parent records is the usual source of lock errors. Schedule the flow outside those windows.
- **Alerting by email only.** Also record errors in a place that can be searched and reported on.
- **Rerunning blindly.** A repeat run after a partial failure can duplicate emails, tasks or updates unless the criteria prevent it.

## Example prompts

- "Review this scheduled flow that updates stale opportunities every night. How many records will it hit in production and what could fail?"
- "Our nightly flow throws unable to lock row errors. Help me find what overlaps with it and how to avoid that."
- "Design a load test for a scheduled flow that creates renewal tasks, using a Partial Copy sandbox."
- "Split this scheduled flow into slices by region and suggest start times so they do not overlap."
- "Write the rerun procedure and failure alert for our scheduled flow that closes inactive cases."
