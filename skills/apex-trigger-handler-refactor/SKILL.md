---
name: apex-trigger-handler-refactor
description: "Use when a legacy Apex trigger holds business logic inline and you need to restructure it into one trigger per object with a handler and service layer, proving with tests that behavior is unchanged."
license: MIT
metadata:
  title: "Apex Trigger Handler Refactor"
  category: "apex-code"
  author: "flowsprite"
  summary: "Step-by-step process to move logic out of a busy Apex trigger into a handler and service layer without changing behavior."
  tags: "apex, triggers, refactoring, handler pattern"
  version: "1.0"
  updated: "2026-11-30"
---
# Apex Trigger Handler Refactor

## When to use

- A trigger contains inline queries, DML, branching and field logic that nobody wants to touch.
- An object has several triggers and nobody can say in what order they run.
- A change request touches a trigger and you need a safe way to restructure it first.
- Tests for a trigger are hard to write because logic is only reachable through DML.
- You are preparing to add new logic to an object and want a clean place to put it.

This skill restructures code. It does not change what the code does. If you also want new behavior, finish the refactor first, then add the behavior as a separate change.

## What you need

Ask for these before starting. If something is missing, state the assumption in your output.

1. **The object and every trigger on it:** source for each trigger, including inactive ones, and any class they call.
2. **Other automation on the object:** record-triggered flows, validation rules, duplicate rules and packaged triggers. Flow Trigger Explorer in Setup shows the flows and their order for each trigger event.
3. **Existing tests:** test classes that exercise the triggers, and the latest coverage per class.
4. **Intended behavior:** a plain description of what the triggers should do, and any known oddities that must be preserved.
5. **Constraints:** a deployment window, API version, sharing keywords in use, and any recursion guards already present.
6. **A sandbox** with realistic data volume, so you can run tests and try bulk loads.

## Process

### 1. Inventory what runs on the object

List every trigger on the object with its events (before insert, after update and so on), its active status, and what it does. Salesforce does not guarantee the order in which multiple triggers on the same object and event run, so overlapping triggers may depend on an order that only happens to hold today. Note every place where one trigger relies on a field value, static variable or record state set by another. Also list flows and other automation that fire on the same save, because the full order of execution decides what the trigger sees.

### 2. Write down behaviors in plain language

For each trigger, write one line per observable behavior: "When the stage changes to Closed Won, create a renewal task for the owner." Mark which events and contexts each behavior belongs to. This list becomes both the test plan and the checklist for moving logic.

### 3. Write characterization tests first

Before touching any trigger, write tests that pin current behavior, even where the behavior looks odd.

- Use a test data factory and a shared setup method. Do not use SeeAllData.
- Cover each behavior from step 2 with at least one test method and a message on every assertion.
- Add a bulk test that inserts and updates 200 records in one DML statement, with a mix of qualifying and non-qualifying records, and assert each record's outcome.
- Add negative tests for validation errors raised with addError and for records that should be left alone.
- Add tests for update paths where old values matter, since handlers will need the old map of records.
- Assert on data (field values, related records, counts), not on the absence of an exception.

Run them against the unchanged code and confirm they all pass. If a test fails on the original code, the test is wrong or you have found an existing defect. Record the defect and decide with the owner whether to preserve or fix it later. Do not fix it inside the refactor.

### 4. Consolidate to one trigger per object

Create a single trigger for the object that declares all events it needs and contains no logic beyond routing:

- It calls a handler, passing in the trigger context variables for the new list, old list, new map, old map and the operation type.
- It switches on the operation type and calls the matching handler method (before insert, before update, after insert and so on).

Move the logic from the other triggers into the handler in the order you determined in step 1, then deactivate or delete the extra triggers. Run the characterization tests after each trigger you fold in. In the sandbox, deactivate old triggers by deploying them as inactive, and confirm in production through your normal change process.

### 5. Build the handler class

The handler receives collections and exposes one method per context. Keep these rules:

- Methods take lists and maps, never a single record, so bulk safety is built in.
- Each method does its own filtering first: build the list of records that actually changed in a relevant field, then pass only those on.
- Before-context methods change fields on the records in place and issue no DML on those same records.
- After-context methods do the related-record work.
- Decide on a sharing keyword on purpose. A trigger itself runs in system context, so match what the original code did and document the choice for the handler class.

### 6. Extract a service layer in small steps

Move one behavior at a time out of the handler into a service class method with a clear name, such as a method that creates renewal tasks for a set of Opportunity Ids.

- Service methods take collections of Ids or records and return results. They do not read trigger context variables directly.
- Queries happen once per method, before loops, into maps keyed by Id.
- DML happens once per object type per method, after loops.
- After each move, run the characterization tests. If one fails, undo that move and move a smaller piece.

Keep each commit or change set to one behavior moved, so a failure points to exactly one step.

### 7. Handle recursion and order deliberately

If the old code used a static Boolean to stop re-entry, do not simply copy it. A flag that blocks all later runs in the same transaction can skip legitimate records. Prefer a static set of record Ids already processed for that behavior. Keep this inside the handler or service, not scattered across the trigger. Re-check the order-sensitive behaviors from step 1 and confirm the new single sequence matches what the tests show.

### 8. Prove governor safety

Run the 200-record bulk tests and compare query and DML counts before and after, reading the Limits class between the startTest and stopTest calls of the Test class. The refactored version should use the same number of queries and DML statements or fewer. Check for queries or DML inside loops in the moved code, and fix them only if the characterization tests stay green.

### 9. Final regression and handoff

Run all local tests in the sandbox. Compare coverage per class against the starting point, and confirm every trigger has coverage. For production deployment Salesforce requires at least 75% overall Apex coverage and passing tests. Write a short note for the team on where to add new logic: a new method in the handler for the context, calling a service method.

## Output format

```
Trigger Refactor Plan: [Object]

Inventory
| Trigger / flow | Events | Active | What it does | Order dependency |

Behavior list
| # | Behavior | Context | Characterization test |

Target structure
- Trigger: [name], routes only
- Handler: [class], methods per context
- Services: [class and methods]

Migration steps
| Step | Behavior moved | From | To | Tests rerun | Result |

Risks and preserved oddities
- [item, decision, owner]

Code
[trigger, handler, service classes, and test classes]

Open questions
- [decision needed]
```

## Quality checklist

- Exactly one trigger exists for the object and it contains no business logic.
- Characterization tests existed and passed before the first change.
- Tests ran after every individual move, not only at the end.
- Handler and service methods accept collections and contain no queries or DML in loops.
- A 200-record bulk test exists for insert and update.
- Old-value comparisons use the old map, and null cases are handled.
- Recursion control is explicit and keyed to records, not a blanket flag.
- Sharing keywords match the original behavior or the change is documented.
- Other automation on the object was reviewed for order effects.
- No behavior was added or removed. Any found defects are listed, not silently fixed.

## Common mistakes

- **Refactoring without tests.** Without tests that pin current behavior, you cannot tell a faithful move from an accidental change.
- **Moving everything at once.** A large rewrite that fails leaves no clue which part broke. Move one behavior and rerun.
- **Leaving a second trigger behind.** Two triggers on one event bring back the unspecified order problem.
- **Passing single records.** A handler method that takes one record invites a query inside a loop.
- **Copying a static Boolean guard.** It can silently skip records in a second pass of the same transaction.
- **Ignoring flows.** A record-triggered flow can change fields after your before trigger runs and fire the update triggers again.
- **Changing sharing by accident.** Adding a sharing keyword to a new class can alter which records queries return.
- **Fixing bugs mid-refactor.** Mixed changes make the tests ambiguous. Log defects and fix them in a follow-up.

## Example prompts

- "This Account trigger has 400 lines of inline logic. Plan a refactor into a handler and service layer and write the characterization tests first."
- "We have three triggers on Opportunity. Inventory them, find order dependencies, and consolidate into one."
- "Here is our trigger and handler. Review it for bulk safety and recursion handling before I deploy."
- "Write the migration steps to move the renewal-task logic out of the Opportunity handler into a service class, with tests to rerun after each step."
- "After the refactor, my after-update test fails only when 200 records are loaded. Help me find what changed."
