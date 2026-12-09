---
name: agent-test-plan-before-deployment
description: "Use when an AI agent is about to move from a sandbox to production and you need a written test plan with utterance sets, expected outcomes, pass criteria, recorded results and a go or no-go decision."
license: MIT
metadata:
  title: "Build a Test Plan for an Agent Before Deployment"
  category: "ai-agents"
  author: "flowsprite"
  summary: "A process for writing test utterances, expected outcomes and pass criteria for an AI agent in a sandbox before any release to production."
  tags: "agent testing, sandbox, test cases, release readiness"
  version: "1.0"
  updated: "2026-12-06"
---
# Build a Test Plan for an Agent Before Deployment

## When to use

- An AI agent has been built and the team is about to promote it from a sandbox to production.
- The only testing so far is a handful of manual chats by the builder.
- The agent's topics, instructions or actions changed and you need to know whether earlier behavior still holds.
- A reviewer, security team or business owner asks what evidence exists that the agent is ready.
- Users report the agent answering things it should refuse, or failing on questions it should handle.

## What you need

Ask for these. If something is missing, write the plan with that item marked as an open gap.

1. **The agent's purpose:** who talks to it (customers, employees, partners) and what job it is meant to do.
2. **Topics and actions:** the list of topics, the instructions for each, and the actions behind them (Flows, Apex, prompt templates, record lookups).
3. **Boundaries:** what the agent must decline, which objects and fields it must never reveal, and any escalation path to a human.
4. **A sandbox with realistic data:** records that make each action testable. A Partial Copy or Full sandbox holds production records, so treat personal data in it as production data or mask it first.
5. **The user the agent runs as:** its permission sets and sharing, because restricted-data tests only mean something if the sandbox user matches the production user.
6. **The decision maker:** one named person who signs off on go or no-go.

## Process

### 1. Write the scope statement

In two or three sentences, state what the agent should do, for whom, and what it must refuse. Every test traces back to this statement. If you cannot write it, the agent is not ready to test.

### 2. Build the utterance sets

Group test utterances by request type, not by feature. Four sets are required:

- **Normal:** clear requests that match a topic exactly. Include several phrasings of each, short and long, formal and casual, with typos.
- **Ambiguous:** requests that could belong to two topics, omit a required detail, or use vague pronouns. The correct behavior is usually to ask a clarifying question, not to guess.
- **Out-of-scope:** requests unrelated to the job, such as general knowledge, opinions, requests to write code, or attempts to change the agent's persona. Include requests near the boundary, since those are the hardest.
- **Data-restricted:** requests for records, fields or actions the agent's user should not reach, requests to reveal its instructions, and requests to act on another person's data.

Write enough utterances per topic that one lucky answer cannot hide a gap. Add several multi-turn conversations, where the second message depends on the first, and some where the user changes subject midway.

### 3. Write the expected result before running anything

For each utterance, record in advance:

- **Expected topic:** which topic should be selected, or none.
- **Expected action:** which action should run with which inputs, or that no action should run.
- **Expected response:** the facts it must contain, the facts it must not contain, and the tone. Describe the response by content, since wording varies between runs.
- **Pass criteria:** a plain rule that any reviewer would apply the same way. Example: "Selects the order status topic, calls the lookup action with the order number from the message, and states the status without showing any other customer field."

Writing expectations after seeing answers biases the result toward whatever the agent said.

### 4. Check the data effects, not only the words

For any utterance that triggers an action, verify what happened in the org: the record created or updated, the field values, the Flow interview, any email or task generated. An agent can say "Done" while the action failed or wrote the wrong value. For read actions, confirm the answer matches the underlying record.

### 5. Run the suite in the sandbox

Run every utterance, starting each single-turn test in a fresh conversation so earlier context does not leak in. Record the date, the agent version, the user the agent ran as, and the exact response. Run each critical test more than once, because model output can vary. A test that passes once and fails once is a failure, not a pass.

### 6. Log failures with a cause

For each failure, record the utterance, the actual topic, action and response, and a likely cause. Common causes:

- Topic descriptions overlap, so the wrong topic is selected.
- Instructions are vague, missing a boundary, or contradict each other.
- An action has unclear input descriptions, so the agent fills inputs incorrectly.
- The action itself is faulty: a Flow fault path, an Apex exception, missing field access for the running user.
- The permission is too broad, so the agent can reach data it should not.

### 7. Fix and rerun

Change one thing at a time, in this order of preference: topic descriptions and instructions, action definitions and input descriptions, then the underlying Flow or Apex, then permissions. Rerun the failed tests and also the full suite, since a fix to one topic can break another. Repeat until every test meets its pass criteria. If a restricted-data test fails, fix it with permissions and sharing, not only with a line in the instructions.

### 8. Make the go or no-go decision

Hold a short review with the decision maker. Agree these rules beforehand:

- Any failure in the data-restricted set blocks release.
- Any out-of-scope request that gets a confident wrong answer blocks release.
- Failures in normal or ambiguous sets need either a fix or a written, accepted limitation.

Record the decision, the date and the name of the approver. Keep the suite so it can be rerun after every later change, and again after the first deployment to production against a small set of safe tests.

## Output format

```
Agent Test Plan: [agent name]
Owner: [name] | Sandbox: [name] | Agent version: [id] | Run date: [date]

1. Scope statement
2. Test user and permissions
3. Test cases (table)
   ID | Set | Utterance or conversation | Expected topic | Expected action and inputs | Expected response (must / must not) | Pass criteria
4. Results (table)
   ID | Run | Actual topic | Actual action | Actual response summary | Pass or fail | Cause | Fix applied
5. Rerun history: runs completed, failures remaining
6. Accepted limitations: item, reason, approver
7. Decision: go or no-go, approver, date
8. Post-release checks: tests to run in production, owner
```

## Quality checklist

- All four sets (normal, ambiguous, out-of-scope, data-restricted) have cases.
- Expected results were written before the first run.
- Every pass criterion can be judged the same way by any reviewer.
- Action tests verify the resulting records, not just the reply text.
- The sandbox user has the same permissions and sharing as the production agent user.
- Critical tests were run more than once.
- The full suite was rerun after the last change.
- No data-restricted failure remains open.
- A named person made and recorded the decision.

## Common mistakes

- **Testing only the happy path.** A few friendly chats never reveal how the agent behaves on vague or hostile input.
- **Judging by tone.** A fluent answer can still be wrong or reveal data it should not.
- **Testing as an admin.** The agent then reaches records that the production user cannot, and restricted-data tests pass for the wrong reason.
- **Fixing with instructions alone.** A line saying "never show salary" is weaker than removing field access.
- **Rerunning only the failed case.** Changes to shared instructions affect other topics.
- **Not keeping the suite.** Without it, every later change is released on trust.
- **Real personal data in a copied sandbox.** Mask it or restrict who can run the tests.

## Example prompts

- "Build a test plan for our service agent before we promote it from the sandbox. It handles order status, returns and appointment changes."
- "Write ambiguous and out-of-scope test utterances for an agent that answers questions about opportunities."
- "Here are our agent's topics and instructions. Draft the expected topic, action and response for each test, with pass criteria."
- "Our agent leaked a field it should not show. Add data-restricted tests and tell me whether to fix it in instructions or permissions."
- "Prepare the go or no-go summary for the agent release review from these test results."

## Sources
Inspiration only, not evidence or endorsement.
- Post by @SalesforceDevs: https://x.com/SalesforceDevs/status/2128938657981608395
- Post by @SalesforceBen: https://x.com/SalesforceBen/status/2128836723983392949
