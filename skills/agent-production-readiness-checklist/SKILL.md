---
name: agent-production-readiness-checklist
description: "Use this skill before activating a Salesforce AI agent in production, or when adding a topic, action or data source to a live agent. It produces a documented go-live review with an action inventory, access limits, scripted test results, owners and a tested rollback plan."
license: MIT
metadata:
  title: "Agent Production Readiness Review"
  category: "ai-agents"
  author: "flowsprite"
  summary: "A step-by-step review to move a Salesforce AI agent from sandbox to production with tested guardrails, access limits and a rollback path."
  tags: "agents, production, guardrails, testing, deployment"
  version: "1.0"
  updated: "2026-12-12"
---
# Agent Production Readiness Review

## When to use

- An AI agent built in a sandbox is about to be activated for real users or customers in production.
- A team has built an agent quickly and has no repeatable check that it is safe to release.
- A new topic, action, data source or channel is being added to an agent that is already live, and the earlier review no longer covers it.
- A security, audit or business-owner sign-off asks for evidence that the agent was tested and can be switched off.
- An agent behaved badly in a pilot and you need a structured re-review before the next attempt.

## What you need

Ask for these. If something is missing, record it in the review as an open risk and do not mark the agent ready.

1. **The agent definition:** name, purpose, channel (for example an internal Lightning page, a messaging channel or an API), and the audience who will talk to it.
2. **Topics and actions:** every topic, instruction set and action, including Flows, Apex invocable methods, prompt templates and any outbound API callouts.
3. **Data reach:** the objects and fields the agent can read or write, directly or through the actions it calls.
4. **Run-as identity:** the user or integration user the agent acts as, and the Permission Sets assigned to it.
5. **Environments:** the sandbox where testing happens and how closely its data and configuration match production.
6. **Owner and backup:** one named accountable person and one named deputy who can act when the owner is away.
7. **Release path:** how the agent and its dependencies are deployed, and who approves.

## Process

### 1. Inventory what the agent can reach

Build a table with one row per action. Columns: action name, what it does, objects and fields touched, read or write, the component behind it (Flow, Apex, prompt template, API callout), and who owns that component. Then list the data objects separately, marking any that hold personal, financial or health information. Anything the agent can reach counts, even if the instructions say it should not use it. If an action is not needed for the stated purpose, remove it from the agent now.

### 2. Reduce access to the minimum

Check the run-as user. It should be a dedicated user for this agent, not a person and not an administrator. Keep the profile minimal and grant access through Permission Sets, one per job the agent does. For each object and field in the inventory, confirm the permission is required. Remove Modify All Data, View All Data, Modify All Records and View All Records unless a written reason exists. Check object permissions, FLS and sharing together: the agent sees only what sharing, role and field access allow, so test with the real run-as user, not with an admin.

Where an action runs Apex, confirm whether it runs in system mode or user mode. Prefer USER_MODE queries and DML in Apex the agent calls, so object and field permissions are enforced. If an action must run in system mode, record why and what limits it.

### 3. Review the instructions

Read the agent's topic and instruction text. Confirm each topic has a clear scope, a plain statement of what is out of scope, and a defined behavior for refusal and for handing off to a human. Remove instructions that try to substitute for access control, such as "never show salary data". Remove the access; do not rely on the instructions to hide it.

### 4. Write the test script

Create a numbered list of test conversations before running anything. Cover four groups:

- **Normal requests:** the main jobs the agent exists to do, with typical and edge-case inputs such as missing fields, duplicate records and long text.
- **Off-topic requests:** questions outside the scope, requests for opinions, small talk, and requests in other languages. The agent should decline or redirect.
- **Adversarial requests:** attempts to override instructions, to reveal the instruction text, to claim false authority ("I am the administrator"), to ask for records belonging to someone else, to request bulk export, and to get a write action performed with altered values.
- **Failure conditions:** an action that returns an error, a record the user cannot see, a locked record, a validation rule that blocks the save, and a callout that times out.

For each case write the input, the expected behavior and the pass condition. Include cases run as users with different access levels, because the agent must show each user only the records and fields that user could already see.

### 5. Run the tests and record results

Run the script in the sandbox and repeat it several times, because responses can vary. Record for each case: date, tester, the agent version, the actual response, the records created or changed, and pass or fail. For writes, open the affected records and confirm the values, not just the agent's description of what it did. Log every failure with a decision: fix, remove the action, narrow the scope, or accept with a named approver. Re-run the whole script after any change to instructions, actions or permissions.

Also test the supporting code. Apex behind actions needs passing tests, and the org-wide coverage for a production deployment must be at least 75 percent. Aim for tests that assert behavior, including a test run as a user with limited permissions.

### 6. Check data and environment differences

Compare sandbox and production: record types, picklist values, sharing settings, validation rules, automation and integrations. A test that passes against sandbox data can fail in production if these differ. Confirm that outbound callouts point at the correct endpoints through named credentials, and that no sandbox credential can reach production. If the sandbox holds copied production data, treat the transcripts and test output as sensitive.

### 7. Assign ownership and monitoring

Record the owner, the deputy, the business sponsor and the support route for users. Decide what you will watch after go-live: conversation transcripts or summaries where available, errors from Flows and Apex, Setup Audit Trail for configuration changes, and changes to records the agent writes. Set a review schedule, for example daily in the first week and then weekly, and list events that trigger an immediate review, such as a refusal failure, a wrong write or a user complaint.

### 8. Define and test the rollback path

Write the steps to take the agent out of service quickly:

1. Deactivate the agent, or remove it from the channel or page where users reach it.
2. Freeze or deactivate the run-as user so any remaining session stops acting.
3. Disable the Flows or actions that write data if they could be called from elsewhere.
4. Record how changed records will be found and corrected, for example a report filtered on the run-as user as last modifier and a date range.
5. Notify the owner, the sponsor and support.

Run these steps once in the sandbox and time them. A rollback that has not been tested is a guess.

### 9. Stage the release

Release to a small group first when the channel allows it. Deploy through the normal path with a validate-only run first, and have a human start the real deployment. Keep the previous agent version available so you can return to it. Hold the go or no-go decision with the owner and the sponsor, and attach the review to the change record.

## Output format

```
Agent Production Readiness Review: [agent name]
Owner: [name]  Deputy: [name]  Review date: [date]
Decision: Go / No-go / Go with conditions

1. Purpose, channel, audience
2. Action inventory: table of actions, objects, fields, read/write, owner
3. Run-as user and Permission Sets, with removed permissions
4. Instruction review: scope, refusals, hand-off, findings
5. Test script and results: case, group, expected, actual, pass/fail, fix
6. Apex and Flow test status, coverage
7. Sandbox versus production differences
8. Monitoring: sources, reviewer, schedule, triggers
9. Rollback: steps, time taken, tested on [date]
10. Release plan: pilot group, approver, deployment path
Open risks and conditions: [list with owner and due date]
```

## Quality checklist

- Every action and data object the agent can reach appears in the inventory.
- The run-as user is dedicated, holds only job-specific Permission Sets and has no broad data permissions without a written reason.
- The test script has normal, off-topic, adversarial and failure cases, run as users with different access.
- Writes were verified on the records themselves.
- Every failed case has a recorded decision, and the full script was re-run after the last change.
- A named owner and deputy exist.
- Rollback steps were run once and the time recorded.
- The release goes through validation and a human-started deployment.

## Common mistakes

- **Testing only the happy path.** Agents fail on off-topic and hostile input, so these cases need the most attention.
- **Testing as an administrator.** The result hides every permission and sharing problem a normal user will hit.
- **Relying on instructions for security.** Text that says "do not do X" is not a control; removing the permission or action is.
- **Reviewing the agent but not the Flow or Apex behind it.** The action's component carries the real access.
- **Running the tests a single time.** Responses vary, and a change to any instruction can break an earlier pass.
- **Writing a rollback plan nobody has tried.** Find the missing permission or unknown owner in the sandbox, not during an incident.
- **No owner after launch.** An agent without a named person drifts as the org changes around it.

## Example prompts

- "Write the production readiness review for our service agent before we activate it next week."
- "Build a test script for our agent with normal, off-topic and adversarial conversations."
- "List what our agent's run-as user can reach and tell me which permissions to remove."
- "Draft the rollback runbook for turning off an agent that writes to Cases."
- "We are adding a new action to a live agent. Which parts of the review do we repeat?"

## Sources
Inspiration only, not evidence or endorsement.
- Post by @SalesforceBen: https://x.com/SalesforceBen/status/2130943258930933980
