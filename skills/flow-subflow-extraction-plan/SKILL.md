---
name: flow-subflow-extraction-plan
description: "Use when the same decision and update logic is copied across several flows and you want to consolidate it into one reusable subflow with a defined input and output contract, then cut callers over safely one at a time."
license: MIT
metadata:
  title: "Flow Subflow Extraction Plan"
  category: "flows-automation"
  author: "flowsprite"
  summary: "Find repeated logic across flows, extract it into a reusable subflow with a clear input and output contract, and replace the copies in safe stages."
  tags: "Subflow, Reuse, Flow Builder, Refactor, Maintenance"
  version: "1.0"
  updated: "2026-12-30"
---
# Flow Subflow Extraction Plan

## When to use

- The same Decision and update logic appears in several flows, and a rule change means editing each copy.
- A past rule change was applied to some flows and missed in others, and the results now disagree.
- You are about to add yet another flow that repeats logic an existing flow already contains.
- A growing set of flows on one object or across objects needs to be simplified before more automation is added.
- You want a refactor plan that can be reviewed, tested and rolled back in stages.

## What you need

Ask for these first. If something is missing, say which step could not be completed.

1. **The list of flows in scope:** names, objects, flow types (record-triggered, screen, autolaunched, scheduled) and active status.
2. **Access to a sandbox** that holds a recent copy of the flows and representative data.
3. **The suspected duplicated logic:** a description, or the elements that look alike across flows.
4. **The business rule in plain words:** what the shared logic should decide or change, and what it must never do.
5. **Sample test records:** a set that covers the normal path, the edge cases and blank values.
6. **Release process:** how changes move from the sandbox to production, and who approves them.

## Process

### 1. Inventory the flows

- List every flow that touches the object or rule in question. Include inactive versions that someone might reactivate.
- For each flow, record the trigger, the entry conditions and the order of the main elements.
- Mark the groups of elements that repeat: the same Decision outcomes, the same Get Records lookups, the same field assignments, the same Update Records step.
- Use Flow Trigger Explorer to see which record-triggered flows share an object and trigger, and note their Trigger Order values. Do not change that order during the refactor.
- Search for hidden callers. Look at other flows, Apex and any component that launches a flow by name before you rename or remove anything.

### 2. Compare the copies

- Put the duplicated blocks side by side. Copies that look alike often differ in one condition, one field or one default value.
- List each difference and ask the business owner whether it is intended. A difference that is a past mistake is fixed in the subflow. A difference that is intended becomes an input variable.
- Decide the scope. Extract only logic that is truly shared. Leave logic that is specific to one flow in that flow.

### 3. Decide whether a subflow fits

- A subflow is an autolaunched flow called from another flow through a Subflow element. It runs inside the caller's transaction and shares its limits.
- Check the flow type of each caller. A before-save record-triggered flow cannot do everything an after-save flow can, so confirm the subflow only uses elements the calling context allows. If the shared logic creates or updates other records, the callers must be in a context that permits it.
- If the shared logic must work on many records at once, plan for a collection input rather than a single record.

### 4. Define the contract

Write the contract before you build anything.

- **Inputs:** each variable the subflow needs, with its data type, whether it is a single value or a collection, and whether it is required. Mark each variable as available for input.
- **Outputs:** each value the caller needs back, such as a Boolean result, a calculated value or a status message. Mark each as available for output.
- Pass in the values the logic needs, not whole records, unless the logic truly reads many fields.
- Do not read global values or the triggering record inside the subflow. Anything it needs comes in through an input variable, so it can be tested alone.
- Pass in anything environment specific, such as record type names or queue names, and look up the record there using `DeveloperName`. Do not hard-code record IDs.
- Give variables clear API names and write a description for each. This is the documentation callers will rely on.

### 5. Build the subflow with its own fault path

- Create the subflow as a new autolaunched flow. Do not edit one of the existing callers into a subflow.
- Name it for what it does, for example the object plus the rule.
- Add a fault connector to every data element and action. The fault path should record the error in a searchable place, and should set an output such as a success Boolean and an error message so the caller can react.
- Keep Get Records, Create Records, Update Records and Delete Records elements out of Loop elements. Build a collection with Assignment elements and run one data element after the loop.
- Add descriptions to the flow and to any element whose logic is not obvious.
- Save it as a version you can activate in the sandbox. A subflow must be active for callers running in production, so plan its release before the callers.

### 6. Capture a baseline

- Before changing any caller, run the sample test records through the existing flows and write down the results: field values, created records, emails and errors.
- Use Debug with rollback mode where possible so the runs do not commit data.
- Keep the same records and the same expected results for the after-test.

### 7. Replace one caller at a time

- Pick the simplest caller first. In the sandbox, save a new version of it.
- Remove the duplicated elements and add a Subflow element. Map each caller value to an input variable and store each output in a caller variable.
- Add a Decision after the Subflow element that checks the output status, and route failures to the caller's own fault handling.
- Run the same test records. Compare field values, created records and errors with the baseline. Any difference is either a defect or an intended fix from step 2, and must be named as one.
- Run a bulk test in the sandbox with a few hundred records, including records that should and should not qualify.
- Confirm governor limits are acceptable. The subflow shares the transaction with its caller, so its queries and DML count against the same limits.
- Only after one caller passes, move to the next. Do not change several callers in one release.

### 8. Release in stages

- Deploy and activate the subflow first.
- Deploy the first updated caller on its own, watch the flow error emails and the fault log, and then continue with the next.
- Keep the earlier version of each caller available so that you can reactivate it if needed.

### 9. Retire the old copies last

- A flow is only a copy to retire once no caller depends on it. Deactivate the old version first. Do not delete it straight away.
- Leave deactivated versions in place for an agreed period, then remove them through your normal release process.
- Update the inventory and add a short note to each caller's description naming the subflow it uses.

## Output format

```
Subflow plan: [proposed name], [objects involved]
Verdict: Ready to build / Needs decisions / Not suitable for a subflow

Inventory
- [Flow name], [object], [trigger], [active or inactive], [duplicated block]

Differences between copies
1. [Flow]: [difference], [intended or mistake], [how handled]

Contract
- Inputs: [name, type, single or collection, required]
- Outputs: [name, type, meaning]
- Fault behavior: [what is logged and what the caller receives]

Cutover order
1. [Caller], [why first], [test result before and after]

Test plan: [numbered cases with expected results]
Rollback: [how to restore each caller]
Not reviewed: [checks skipped and the missing input]
```

## Quality checklist

- Every duplicated block is listed with the flows that contain it.
- Every difference between copies is marked as intended or as a mistake.
- Every input and output has a type, a description and a required flag.
- The subflow reads no values from outside, and uses no hard-coded record IDs.
- Every data element and action has a fault connector, and the caller checks the result.
- No data element sits inside a Loop.
- The same test records were run before and after each caller change, with results compared.
- A bulk case is included in the tests.
- Callers are changed and released one at a time, and old copies are deactivated last.
- Hidden callers were searched for before anything was retired.

## Common mistakes

- **Extracting too much.** A subflow that tries to serve every caller becomes a pile of switches. Extract the shared rule and keep caller-specific steps in the caller.
- **Merging differences without asking.** Copies that disagree may hide a real business exception. Confirm each difference before it is lost.
- **Reading the triggering record inside the subflow.** This ties it to one caller. Pass values through inputs.
- **Skipping the fault path in the subflow.** An unhandled fault rolls back the whole transaction and shows the user a generic error.
- **Testing only one record.** Debug runs a single interview. Only a multi-record load shows query and DML limit problems.
- **Changing all callers at once.** If results differ, you cannot tell which change caused it.
- **Deleting old flows early.** Deactivate first and keep them until the new setup has run cleanly.
- **Forgetting release order.** If a caller reaches production before the subflow is active, the caller fails.

## Example prompts

- "We have six record-triggered flows on Opportunity that all repeat the same discount approval check. Help me plan a subflow to replace them."
- "Here are three flows that update Account rating the same way. Compare them and list the differences before I merge the logic."
- "Define the input and output variables for a subflow that sets a case priority from account tier and issue type."
- "I built a subflow and need a test plan to prove my first caller behaves the same as before."
- "Which order should I cut over these five flows, and when can I deactivate the old copies?"
