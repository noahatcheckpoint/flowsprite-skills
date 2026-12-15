---
name: design-apex-actions-for-agent-invocation
description: "Use when exposing custom Apex logic to an AI agent as an invocable action, or when fixing an existing action that gets vague inputs or returns unbounded, raw or confusing output."
license: MIT
metadata:
  title: "Design Apex Actions for Agent Invocation"
  category: "ai-agents"
  author: "flowsprite"
  summary: "A process for writing invocable Apex methods that an AI agent can call safely, with clear inputs, bounded outputs, and predictable errors."
  tags: "invocable apex, agent actions, input validation, error handling, bulkification"
  version: "1.0"
  updated: "2026-12-15"
---
# Design Apex Actions for Agent Invocation

## When to use

- You are about to expose custom Apex logic to an agent as an action.
- An existing invocable method is being called by an agent and receives vague, missing or wrongly typed inputs.
- An action returns very large result sets, raw exception text or internal field names that confuse the agent.
- A security or architecture reviewer asks how an agent-callable action protects data.
- You are converting a utility class that does many things into actions an agent can choose between.

## What you need

Ask for these. If something is missing, write the design with that item marked as an open gap.

1. **The job in one sentence:** what the business user wants done, in their words, not the class name.
2. **The objects and fields involved:** which are read, which are written, and which the agent must never see.
3. **The running user:** the user or permission sets the agent runs as, since field and object access depends on it.
4. **Callers:** whether the method will be called by an agent only, or also by Flow Builder, other Apex or a button. This decides how bulk-safe it must be.
5. **Failure cases:** what a user could reasonably get wrong (no match found, several matches, closed record, missing permission).
6. **A sandbox with test data:** records for the success path, the empty path and the many-match path.

## Process

**1. Define one narrow job.**
Write the action's purpose as a verb and an object, for example "Find open cases for an account" or "Create a follow-up task for an opportunity". If the sentence needs the word "and", split it into two actions. A narrow action gives the agent a clear choice and gives you a small surface to test and secure. Separate read actions from write actions so that the riskier one can be gated on its own.

**2. Shape the method signature.**
The platform allows one invocable method per class, so plan one class per action. The method must be static and public or global, and it takes a single list parameter and normally returns a list. Use a small inner request class for inputs and a small inner response class for outputs rather than loose primitives. Keep the number of inputs low. Prefer an identifier the agent can obtain from the conversation or a previous action (a record Id, a case number) over a free-text description that must be parsed.

**3. Write labels and descriptions for the agent.**
The agent decides whether and how to call the action from text you write. Give the method a plain-language label and a description that states what it does, when to use it and when not to. Annotate each input and output variable with a label and a description, and mark inputs required only when the logic truly cannot proceed without them. For each parameter state:

- the meaning in business terms,
- the expected format (for example, an 18-character record Id, or a date in a named format),
- allowed values for picklist-style inputs, spelled exactly as the code expects,
- what to do when the value is unknown (ask the user, or call another action first).

Avoid internal jargon, abbreviations and API names the user never sees.

**4. Validate inputs early.**
Before any query or DML, check each request: null or blank values, malformed Ids, values outside the allowed list, text that is too long, and date ranges that make no sense. Collect the problems per request. Do not let one bad request stop the other requests in the same list; return a failed response for that item and continue. Validation messages should say what is wrong and what a valid input looks like, in a sentence the agent can relay.

**5. Write bulk-safe logic.**
Assume the method may receive a list of requests. Gather the keys from all requests first, run one query for the set using a bound collection, build a map, then loop over the requests and read from the map. Collect records to change in a list and perform one DML statement per object at the end. Never place a query or DML statement inside a loop. A synchronous transaction allows 100 SOQL queries and 150 DML statements, so a pattern that spends one of each per request fails once the list grows. Return the responses in the same order as the requests, with the same count, so that each result can be matched to its input.

**6. Enforce sharing and field security.**
Declare the class with sharing so record visibility follows the running user. Use USER_MODE in SOQL and DML so object permissions and FLS are enforced, and catch the resulting access failure to turn it into a structured error. Query only the fields the action needs and return only the fields the agent needs. If the action must read data the user cannot normally see, treat that as a design decision to review with a security owner, and document it; do not add system-mode access just to make a test pass.

**7. Cap and shape the output.**
Add a LIMIT to every query that can return several rows, and choose the cap deliberately (a small number the agent can summarize). Order the results in a meaningful way, for instance by CreatedDate DESC. When more rows exist, return a flag or count that says the list was truncated, so the agent can tell the user and suggest narrowing the request. Return plain values and short text fields. Do not return whole sObjects, long text bodies, or related data the job does not need.

**8. Return structured errors.**
Wrap the main logic so that expected failures never escape as raw exceptions. Each response carries a Boolean success value, a short error code from a fixed list (for example INVALID_INPUT, NOT_FOUND, MULTIPLE_MATCHES, ACCESS_DENIED, SAVE_FAILED), and a plain-language message safe to show a user. Catch DmlException and access errors separately and translate them. Do not put stack traces, query text, record Ids of unrelated records or internal class names in the message. Log technical detail for administrators through your normal logging approach, and keep that out of the response.

**9. Handle ambiguity and side effects.**
When several records match, return the candidates (capped) with a MULTIPLE_MATCHES code instead of choosing one silently. For write actions, make the response state exactly what changed (record Id, fields set) so the agent can confirm it truthfully. If the action can be repeated safely, say so; if repeating creates duplicates, check for an existing record first.

**10. Test it as the agent will use it.**
Write Apex tests with TestSetup data and no SeeAllData. Cover a single request, a large list of requests that exceeds the batch sizes of a typical loop, blank inputs, a no-match case, a many-match case, a truncated result and a restricted user (run as a user with a limited permission set and assert the ACCESS_DENIED outcome). Make sure the org meets the platform's required deployment coverage threshold, and write meaningful assertions on the response fields, not just line coverage. Then register the action with the agent in a sandbox and try realistic phrasings, including incomplete ones, to see whether the descriptions lead the agent to supply the right inputs.

## Output format

```
Agent Action Design: [action label]
Owner: [name] | Class: [name] | Run-as user: [user or permission set] | Date: [date]

1. Job statement (verb + object, one sentence)
2. Label and description shown to the agent (including when not to use)
3. Inputs (table)
   Name | Label | Description | Type and format | Required | Allowed values | Validation rule
4. Outputs (table)
   Name | Label | Description | Type | Notes
5. Error codes (table)
   Code | Trigger | Message shown to the user
6. Security: sharing keyword, USER_MODE use, fields read and written, exclusions
7. Limits: bulk behavior, query cap, truncation flag
8. Test cases: single, bulk, blank, no match, many match, truncated, no access
9. Open gaps and reviewer sign-off
```

## Quality checklist

- The action does one job and its description says when not to use it.
- Every input and output has a label and a plain-language description.
- Inputs are validated before any query or DML.
- No query or DML statement sits inside a loop.
- Responses match the requests in count and order.
- The class uses sharing, and queries and DML run in USER_MODE.
- Every multi-row query has a LIMIT and a truncation indicator.
- Failures return a success flag, a fixed error code and a safe message; no raw exception reaches the agent.
- Tests cover bulk input, restricted users and each error code.
- The action was tried through the agent with incomplete and differently worded requests.

## Common mistakes

- **One action with a mode parameter.** An input such as "operation type" makes the agent guess. Build separate actions.
- **Free-text inputs that the code must parse.** Ask for an identifier or a picklist value instead.
- **Descriptions written for developers.** The agent reads them as instructions, so write them in business language.
- **Returning whole records.** This exposes fields the job does not need and floods the agent with text.
- **Unbounded queries.** A broad request can return an enormous list. Cap it and say when it was capped.
- **Throwing exceptions to signal normal outcomes.** "No record found" is an expected result and belongs in an error code.
- **Running in system mode to avoid permission errors.** Fix the permission set or the design instead.
- **Testing as an administrator.** Access failures stay hidden until a real user hits them.
- **Hiding data with prompt text.** Remove the field from the query and the response; do not rely on the instructions to conceal it.

## Example prompts

- "Design an invocable Apex action that lets an agent find open cases for an account. Give me the label, parameter descriptions, error codes and a capped response."
- "Review this Apex class that an agent will call. Check bulk safety, sharing, USER_MODE and whether the errors are structured."
- "Rewrite these input and output variable descriptions so an agent knows what to pass and when not to call the action."
- "Split this utility class that creates, updates and closes tasks into narrow agent actions, and list the error codes for each."
- "Write the Apex tests for this agent action, including a large bulk list and a restricted user without object access."

## Sources
Inspiration only, not evidence or endorsement.
- Post by @SalesforceDevs: https://x.com/SalesforceDevs/status/2132241667344265675
