---
name: record-triggered-flow-order-of-execution-check
description: "Use before adding or changing automation on a Salesforce object that already has several flows, Apex triggers, validation rules or legacy workflow. It produces a written map of what runs in save order, a list of conflicts, and a plan to resolve each one."
license: MIT
metadata:
  title: "Order of Execution Conflict Check for Record Changes"
  category: "flows-automation"
  author: "flowsprite"
  summary: "Map every automation on one object in save order to spot conflicts between flows, triggers, validation rules and workflow before adding another one."
  tags: "order of execution, record-triggered flow, apex trigger, conflicts, automation audit"
  version: "1.0"
  updated: "2026-12-24"
---
# Order of Execution Conflict Check for Record Changes

## When to use

- A field on one object ends up with a value nobody can explain, or flips between values after save.
- You are about to add a record-triggered flow, Apex trigger, validation rule or workflow rule to an object that already has automation.
- A data load or integration behaves differently from single-record edits on the same object.
- You inherited an org and need to understand one busy object (Opportunity, Account, Case, Lead) before touching it.
- Several flows on one object were built by different people and nobody knows how they interact.

## What you need

1. **The object and the change in question:** the API name, and what you plan to add or what is misbehaving.
2. **An inventory source:** access to Setup for flows, validation rules, workflow rules and duplicate rules, plus the Apex trigger and handler classes. A metadata retrieve with the CLI is ideal. A MetadataComponentDependency query can help find automation that references a field.
3. **A sandbox with realistic data:** a Partial Copy or Developer Pro sandbox is preferred, so you can trace real records without risk.
4. **Sample records:** one that should trigger the troublesome behavior, one that should not, and one created through the path that fails (UI, API, data load).
5. **Debug tooling:** debug logs, the flow Debug run, and Flow Trigger Explorer for the sequence of flows on the object.

If you only have descriptions, say so in the output. A map built from memory is a hypothesis, not a finding.

## Process

### 1. Inventory every automation on the object

Build a table with one row per item: name, type, active or inactive, trigger event (create, update, delete), entry conditions, fields it reads, fields it writes, other objects it touches. Cover:

- Record-triggered flows, split into before-save (fast field updates) and after-save (actions and related records), including asynchronous paths and scheduled paths.
- Apex triggers, including every handler or framework class they call.
- Validation rules and duplicate rules.
- Legacy workflow rules and any legacy process automation still active.
- Assignment rules, auto-response rules and escalation rules (Case and Lead).
- Roll-up summary fields on parents, and flows or triggers on child objects that write to this object.
- Integrations that write back to the object.

Include inactive items in a separate list. Record whether a flow has more than one active version in view, since only the active version runs.

### 2. Place each item in the save order

Use the platform order for a record save, roughly as follows:

1. The record is loaded and new values overwrite old ones; system validation runs for UI saves.
2. Before-save record-triggered flows run.
3. Apex before triggers run.
4. System validation runs again, then custom validation rules, then duplicate rules.
5. The record is saved to the database but not yet committed.
6. Apex after triggers run.
7. Assignment rules, auto-response rules, then workflow rules run. A workflow field update causes the before and after update triggers to fire once more.
8. Escalation rules run.
9. After-save record-triggered flows run.
10. Roll-up summary and cross-object recalculation happen, and the parent may go through its own save cycle.
11. The transaction commits, then post-commit work runs: email sends, asynchronous flow paths, queued Apex.

Treat this list as the skeleton and confirm details against current Salesforce documentation for your release. Within one step, order matters too: flows sharing the same trigger run by their Trigger Order value (set it deliberately, then check it in Flow Trigger Explorer), while multiple Apex triggers on one object have no guaranteed order. Recommend one trigger per object.

### 3. Build the field write matrix

Make a grid with fields as rows and automation items as columns, in save order. Mark R for reads and W for writes. Then scan for:

- **Double writes:** a field written by two or more items. The last writer wins, and the earlier value may have been read by something in between.
- **Read-before-write:** a validation rule or trigger reads a field that a later after-save flow populates, so it sees the old value.
- **Stale reads:** an after-save flow reads a formula or roll-up field that has not recalculated yet.
- **Hidden second pass:** a workflow field update that makes triggers run again, so trigger logic executes twice in one transaction.

### 4. Check recursion and re-entry

- An after-save flow or after trigger that updates its own triggering record starts another save cycle. Confirm entry conditions (record changed to meet the criteria, ISCHANGED or PRIORVALUE style checks) stop the second pass from repeating the work.
- Look for cross-object loops: object A automation updates B, and B automation updates A.
- In Apex, a static Boolean guard stops re-entry for the whole transaction, which can also skip legitimate later work on different records. Prefer a guard that tracks record IDs already processed.
- Remember that records arrive in chunks of up to 200 in a trigger, and that all flows and triggers in a transaction share one set of governor limits. Count SOQL and DML across the whole chain, not per tool.

### 5. Trace sample records in the sandbox

- Turn on a debug log for the test user at a level that shows flow and Apex events and validation rules.
- Save the three sample records one at a time, then repeat as a batch through the data loader or API.
- Match the log sequence against your map. Note every place the real order differs from your prediction, and fix the map.
- Use the flow Debug run for single-flow detail, and rollback mode to avoid committing data.
- Capture field values before and after each step for the fields flagged in the matrix.

### 6. Classify and resolve each conflict

For each conflict, assign a severity (data wrong, limit risk, or confusing but harmless) and pick a fix:

- **Consolidate:** merge overlapping flows on the same object and trigger into one flow per trigger event, or hand all logic for one event to one owner (flow or Apex, not both for the same field).
- **Move earlier:** change an after-save flow that only sets fields on its own record into a before-save flow, removing an extra save cycle.
- **Tighten entry conditions:** make automation run only when its inputs change.
- **Reassign ownership:** each field should have one writer. Document it.
- **Retire legacy:** rebuild workflow rules in a flow, test, then deactivate the old rule.
- **Set the order explicitly:** Trigger Order for flows; a single trigger handler with a defined sequence for Apex.

Do not fix by adding more automation on top. Sequence fixes so each can be tested alone in the sandbox.

### 7. Record and publish the map

Store the table, matrix and decisions where the team will find them, and update them whenever automation on the object changes.

## Output format

```
Object: [API name]
Scope: [what was inventoried, what was not]

Automation in save order
1. [Step] | [Name] | [Type] | [Event] | [Entry condition] | Writes: [fields]
...

Field write matrix (only contested fields)
[Field]: written by [item A] then [item B]; final value [x]; read by [item C] at step [n]

Conflicts (highest risk first)
1. [Severity] [Short title]
   Evidence: [log line or record trace]
   Impact: [what goes wrong and when]
   Resolution: [specific change, owner, test]

Recursion risks: [list]
Limit risks: [combined SOQL, DML, CPU concerns]
Not verified: [anything inferred, not traced]
Recommended change sequence: [numbered]
```

## Quality checklist

- Every active automation on the object appears in the inventory, including child-object and integration writers.
- Each item sits at a specific step in the save order, not just a category.
- Every field written twice is listed with the final writer.
- Each conflict has evidence from a sandbox trace or is marked as unverified.
- Recursion and cross-object loops were checked explicitly.
- A bulk trace was run, not only single-record saves.
- Each resolution names one owner for the field and a test to prove it.
- The map has a place to live and an update rule.

## Common mistakes

- **Mapping only flows.** Apex triggers, workflow field updates and validation rules shape the result just as much, and are often forgotten.
- **Trusting the order of two Apex triggers.** Their order is not guaranteed. Consolidate them.
- **Ignoring the second pass after a workflow field update.** Trigger logic runs again and can double-count or create duplicates.
- **Testing one record.** Chunking, shared limits and selective entry conditions only show up in a batch.
- **Fixing recursion with a flag field alone.** Tighten entry conditions first; a flag adds a field and another write.
- **Testing in an empty sandbox.** Without realistic data, conflicts that depend on record state never appear.
- **Leaving the map in someone's head.** Without a written record, the next automation repeats the problem.

## Example prompts

- "Map everything that fires when an Opportunity is saved in our org. Here are the flow and trigger files. Find fields written twice."
- "Before I add a before-save flow on Case, check how it interacts with the existing Apex trigger and workflow rules."
- "StageName keeps reverting after save on Opportunity. Help me trace which automation overwrites it."
- "We have five record-triggered flows on Account. Propose a consolidation plan and the Trigger Order for what remains."
- "Write a sandbox test plan to trace a bulk update of 200 Leads through all automation and spot recursion."
