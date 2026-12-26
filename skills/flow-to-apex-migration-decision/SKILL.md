---
name: flow-to-apex-migration-decision
description: "Use when deciding whether complex automation should stay in Flow, move to Apex, or be split into a flow that calls an Apex action. It produces a scored decision with reasons, a handoff plan, a named owner and review triggers."
license: MIT
metadata:
  title: "Flow Versus Apex Decision for Complex Automation"
  category: "flows-automation"
  author: "flowsprite"
  summary: "Decide whether a piece of automation should stay in Flow, move to Apex, or be split, using volume, complexity, testing and maintenance criteria."
  tags: "flow, apex, automation design, decision guide"
  version: "1.0"
  updated: "2026-12-26"
---
# Flow Versus Apex Decision for Complex Automation

## When to use

- A record-triggered flow has grown so many branches, loops and subflows that nobody can explain it from the canvas.
- A requirement involves callouts, complex collections, or logic that is awkward to express with Flow Builder elements, and the team is arguing about the tool.
- A developer proposes replacing a flow with Apex, and the admins who maintain the object have not been asked.
- An admin proposes adding yet another decision path to an existing flow, and you need to judge whether the flow is still the right home.
- You are designing new automation on an object where admins and developers share ownership, and you want the tool chosen before anything is built.
- Requirements changed on automation that was decided earlier, and the decision needs a fresh look.

## What you need

Ask for these first. If something is missing, say which criteria could not be scored.

1. **The requirements:** a plain list of what the automation must do, written as separate statements. If the automation already exists, add an export of the flow or the Apex class and trigger.
2. **Object and trigger context:** the object, when it must run (before save, after save, scheduled, on demand, from a user screen), and whether the user waits for it.
3. **Volume:** typical and peak records per transaction, including data loads and integrations that write to the same object.
4. **External calls:** any callouts, the systems involved, and how failures must be handled.
5. **Other automation on the object:** flows, Apex triggers, validation rules and anything else that fires on the same save. Flow Trigger Explorer helps list the flows.
6. **Maintainers:** who will change this automation in a year, their skills, and whether admins must be able to edit it without a developer.
7. **Test and release setup:** a sandbox for prototyping, the deployment path, and the team's expectations for tests.
8. **Constraints:** security context (user mode or system mode), required error handling, audit needs and deadlines.

## Process

### 1. Write the requirements as separate statements

- Break the request into single, testable statements. "When an opportunity reaches Closed Won, create a renewal and notify the owner" is two statements.
- Mark each statement as must-have or nice-to-have.
- Note which statements depend on each other, so you can see where the automation could be split cleanly.

### 2. Choose the criteria

Use these as the default set and add team-specific ones if needed.

- **Bulk volume:** how many records a single transaction handles. Flow processes bulk saves, but flow and Apex share the same per-transaction governor limits for queries, DML statements and CPU time. A per-record data element inside a loop spends those limits quickly.
- **Branching depth:** how many nested decisions, loops and subflows the logic needs. Count the elements, not the lines.
- **Callouts:** whether the logic calls an external system, and whether it needs retries, custom parsing or careful error handling.
- **Data shape:** whether the logic needs maps, sets, sorting, recursion or comparisons across related records that are awkward as collection variables.
- **Unit testing:** whether the logic needs repeatable automated tests with many scenarios. Apex deployed to production must meet the org-wide coverage threshold, and its tests give precise regression checks. Flow can be checked through flow tests and debug runs, but scenario coverage is narrower.
- **Maintainer skill:** who can safely change it. Automation owned by admins but built in Apex creates a dependency on a developer for every edit.
- **Transparency:** whether admins and auditors need to read the logic visually.
- **Change frequency:** whether business rules such as thresholds, routing and field values change often.
- **Execution order and recursion risk:** how many other automations fire on the same save, and whether this one can trigger itself.

### 3. Score each requirement

- Mark each statement against each criterion as favors Flow, favors Apex, or neutral. Keep it a simple three-way mark; weighted numbers give false precision and hide the reasons.
- Write one sentence of reasoning for every mark that is not neutral.
- Treat a hard blocker as decisive. A need the flow elements cannot meet, or a need that admins must edit without code, outweighs a pile of soft marks.
- Look for clusters. Often most statements favor Flow and one or two favor Apex.

### 4. Consider a split before choosing one tool

- Keep declarative orchestration, simple field updates, notifications and approvals in Flow.
- Move the hard part into an invocable Apex action that the flow calls. The admin keeps the visible process and the developer owns one tested class.
- Give the Apex action a clear contract: inputs, outputs, bulk behavior and error messages the flow can display.
- Do not let a flow and an Apex trigger both update the same fields on the same object. Pick one owner per field.
- If the whole automation favors Apex, plan to remove the old flow rather than leaving both active.

### 5. Prototype the riskiest step in a sandbox

- Identify the step most likely to break the choice: the largest volume, the deepest branch, or the callout.
- Build only that step in the candidate tool in a sandbox.
- Test with a bulk load close to the expected peak, plus records that should not qualify and records with blank fields.
- Check the debug logs for limit use: queries, DML, CPU time and heap.
- For Apex, write the tests, including a bulk test, and use a callout mock for callouts. For Flow, run debug and flow tests with realistic data.
- If the prototype misses a limit or becomes unreadable, change the decision before building the rest.

### 6. Decide the owner and the handoff

- Name one accountable owner for the automation. A shared "the team" is not an owner.
- Record who may edit it, who reviews changes, and who is called when it fails.
- For Apex: document the class purpose, the test class and the deployment path. Give admins a short note on which values are configurable (custom metadata or custom settings) and which need code changes.
- For Flow: document the entry criteria, the fault paths and naming conventions, and have a developer review anything that grows past what a newcomer can read in one sitting.
- Plan the training or pairing session for whoever inherits it.

### 7. Record the decision and set a review trigger

- Write the decision, the reasons, the rejected options and the prototype findings in the place the team keeps design records.
- State what would reopen the decision: volume crossing a stated level, a new callout, a maintainer leaving, or a new automation on the same object.
- Add the review to the release checklist so changes to the automation prompt a quick look at the decision.

### 8. Plan the migration if the choice changes

- Build the new version inactive and deploy it alongside the old one.
- Compare the results on the same test data before switching.
- Deactivate the old automation in the same release that activates the new one, so both never run together.
- Keep the old version available for rollback for a defined period, then delete it and note the date.

## Output format

```
Automation: [name], [object], [trigger timing]
Decision: Stay in Flow / Move to Apex / Split (Flow plus Apex action)
Owner: [name or role]  Reviewer: [name or role]

Requirements and scores
1. [Requirement] - Must/Nice
   Volume: [Flow/Apex/Neutral] - [reason]
   Branching: [..] - [reason]
   Callouts: [..] - [reason]
   Testing: [..] - [reason]
   Maintenance: [..] - [reason]

Blockers: [hard constraints that decided it, or none]

Prototype
- Riskiest step: [what]
- Environment and volume: [details]
- Result: [limit use, readability, test outcome]

Handoff plan
- Who edits: [..]
- Documentation and tests: [..]
- Configurable values: [..]
- Training: [..]

Migration steps: [or not applicable]
Revisit when: [triggers]
Not assessed: [missing inputs and skipped criteria]
```

## Quality checklist

- Requirements are listed as separate statements, not one paragraph.
- Every non-neutral score has a written reason.
- A split was considered before an all-or-nothing choice.
- The riskiest step was prototyped, or the absence of a prototype is stated.
- Bulk behavior was checked against the transaction limits.
- Other automation on the same object and its execution order were reviewed.
- One named owner exists, plus a reviewer.
- The maintainers can actually edit what was chosen.
- The decision records rejected options and the conditions that reopen it.
- If Apex was chosen, tests including a bulk case are planned.

## Common mistakes

- **Choosing by habit.** Developers default to Apex and admins default to Flow. Score the criteria instead.
- **Ignoring who maintains it.** Apex that only one person understands is a risk for the admins who own the object. Plan the handoff before building.
- **Growing the flow forever.** When a flow needs nested loops, many subflows and workarounds for missing data structures, treat that as a signal to reassess.
- **Moving everything to Apex for one hard step.** Extract the hard step into an invocable action and keep the rest visible.
- **Skipping the prototype.** Opinions about limits and readability stay weak until a bulk test shows the facts.
- **Leaving both versions active.** A flow and a trigger doing the same job write the same fields twice and can cause recursion.
- **No owner.** Without a named person, nobody updates the decision when requirements change.
- **Forgetting tests.** Apex without a bulk test and a callout mock will fail at deployment or in production.

## Example prompts

- "Our lead routing flow has dozens of elements and three nested loops. Should it stay in Flow or move to Apex?"
- "Help me score these five requirements for an order sync that calls an external system and decide where each piece should live."
- "A developer wants to replace our opportunity flow with a trigger. Write the decision record, including the handoff plan for the admins."
- "Design a sandbox prototype to test whether a bulk account hierarchy update fits in a record-triggered flow."
- "We chose to split into a flow plus an invocable Apex action. Write the contract for the action and the migration steps."
