---
name: apex-governor-limit-hardening
description: "Use when existing Apex works for one record but fails in bulk loads, integrations or mass updates because of SOQL or DML in loops and unbounded queries. It audits entry points, fixes risky paths with collections and maps, and proves the result with a 200-record test that asserts on the Limits class."
license: MIT
metadata:
  title: "Apex Governor Limit Hardening"
  category: "apex-code"
  author: "flowsprite"
  summary: "Walk existing Apex through bulk scenarios to find SOQL and DML inside loops and limit risks, then fix them with collections and maps."
  tags: "apex, governor limits, bulkification, performance"
  version: "1.0"
  updated: "2026-12-02"
---
# Apex Governor Limit Hardening

This skill audits existing Apex for governor limit risk, repairs the risky paths, and proves the repaired code handles a bulk batch. The goal is evidence: a test that pushes 200 records through the path and checks limit consumption, not a code read that concludes it looks fine.

## When to use

- A trigger, service or batch class works in the UI for one record but fails during a data load, an integration sync or a mass update.
- Logs show errors about too many SOQL queries, too many DML statements, too many query rows, or CPU time.
- You inherited Apex and need to know which paths are unsafe before a migration or an integration go-live.
- A code review found a query or DML statement inside a for loop and you want a full sweep, not a single fix.
- You need a bulk test that will fail if someone reintroduces a loop query later.

## What you need

Ask for these first. If something is missing, state the assumption in the report.

1. **The code:** trigger, handler, service, batch, queueable and any helper classes they call.
2. **Entry points:** trigger events, invocable methods, REST resources, controllers, scheduled and async jobs, and any flow that calls Apex.
3. **Expected volumes:** the largest batch a real user, integration or load will send. Default to 200 records per trigger invocation.
4. **Execution context:** synchronous or asynchronous, since some limits differ.
5. **Other automation on the same objects:** flows, other triggers and managed package code, because limits are shared across one transaction.
6. **Existing tests:** so you can extend them instead of duplicating them.

## Process

### 1. Recall the limits you are auditing against

These are per transaction. In synchronous Apex: 100 SOQL queries, 150 DML statements, 50,000 rows returned by SOQL, 10,000 rows processed by DML, 100 callouts, and 10 seconds of CPU time. In asynchronous Apex the SOQL query limit is 200 and CPU time is 60 seconds. A trigger receives records in chunks of up to 200, so a large load runs several trigger invocations inside one transaction, and limits accumulate across those chunks. Check current values in the platform documentation before quoting them in a report.

### 2. Trace every entry point

For each entry point, follow the call tree down through every helper. Build an inventory with one row per operation:

- Location (class, method, line).
- Operation type: SOQL, DML, callout, or a method that hides one of these.
- Whether it sits inside a loop, directly or through a method called from a loop.
- Whether it is unbounded: no WHERE clause, no LIMIT, or a filter on a non-indexed field.

Search for hidden cases: a getter or utility method that queries, an insert inside a helper, a loop that calls a method that calls a loop. Also note recursion: a trigger whose DML fires itself again multiplies every operation.

### 3. Score the risk

Rank each finding by what happens at 200 records.

- **Critical:** SOQL or DML in a loop over trigger records. One batch of 200 breaks the limit.
- **High:** unbounded queries, or queries that can return over 50,000 rows as data grows.
- **Medium:** nested loops with heavy CPU work, string concatenation in loops, repeated describe calls.
- **Low:** correct code with no headroom, where a small increase in volume would breach a limit.

### 4. Fix with collections and maps

Apply the same pattern every time.

1. First loop: collect the Ids or keys into a Set.
2. Run one query with a WHERE clause using IN and the bound set, once, outside any loop.
3. Put the results in a map keyed by Id, or a map from Id to a list of child records when you need grouping. For a simple lookup by Id, construct the map directly from the query result.
4. Second loop: read from the map, change records in memory, and add them to a list for updates or inserts.
5. After the loop, perform one DML statement on the list.

For callouts, collect the work and send it in one request where the endpoint accepts a batch, or move it to a queueable. Callouts cannot run synchronously in a trigger, so enqueue an async job from the trigger.

For DML, consider the Database class update or insert methods with the allOrNone argument set to false and inspect the results, when partial success is acceptable, so one bad row does not roll back the batch. Say in the report which behavior you chose and why.

### 5. Make queries selective and bounded

- Filter on indexed fields where possible: record Id, lookup and master-detail fields, external Id fields, and fields the org has asked to have indexed.
- Avoid leading wildcards in LIKE filters and avoid negative operators on large objects, since they tend to defeat indexes.
- Query only the fields you read. Do not return all child rows when you only need a count; use an aggregate.
- Add LIMIT when the code needs only one or a few rows. Add a filter instead of a limit when correctness depends on the full set.
- Use the Query Plan tool to check whether a filter is selective on a large object.
- For work that may exceed 50,000 rows, move to a batch class or a SOQL for loop so records are processed in chunks.

### 6. Reduce CPU and heap pressure

Remove repeated work inside loops: describe calls, repeated map rebuilds, and rebuilding the same string. Skip records early when the field of interest did not change, by comparing the new value to the value in the old map of the trigger context. Do not assign huge query results to a variable if a SOQL for loop would stream them.

### 7. Write the bulk proof test

Create a test class that proves the fixed path.

- Build 200 records with a test data factory, in one list, and run the real entry point once: a single insert or update of the whole list, or a single call to the service method.
- Include a mixed set where some records qualify and some do not, and assert each record outcome.
- Wrap the action between the startTest and stopTest methods of the Test class so setup work does not count against the budget.
- Inside the block, after the action, read the getQueries, getDmlStatements, getDmlRows and getCallouts methods of the Limits class. Assert they are at or below a ceiling you chose for that path, with a message naming the behavior. Pick the ceiling from the number of distinct operations in the fixed code, not from a guess.
- For async paths, assert on the result after stopTest, and measure limits inside the async job's own test where you can.
- Assert on the data outcome as well, so a path that skips the work cannot pass on low counts.

Avoid SeeAllData=true. Use a callout mock for any callout, with one mock per scenario.

### 8. Verify and compare

Run the new test against the original code first when possible, and confirm it fails. Then run it against the fix and confirm it passes. Run the local test suite for the affected classes, for example with the RunLocalTests level, to catch regressions. Note any other automation that still contributes to shared limits.

## Output format

```
Governor Limit Audit: [area or class names]

Scope and assumptions
- Entry points: ...
- Volume assumed: ...

Findings
| # | Location | Operation | In loop? | Unbounded? | Risk | Fix |

Changes made
- [class and method]: before pattern, after pattern

Bulk proof
- Test class and method: ...
- Records per run: ...
- Limit assertions: queries ceiling N, DML statements ceiling N, DML rows ceiling N, callouts ceiling N

Residual risk
- [shared limits, other automation, data growth, items not fixed and why]

Code
[changed classes, then the test class]
```

## Quality checklist

- Every entry point has an inventory row for each SOQL, DML and callout, including those in helpers.
- No query, DML statement or callout remains inside a loop, directly or through a called method.
- Each query has a selective filter or a stated reason it has none.
- The bulk test uses 200 records in one operation, not a loop of single-record operations.
- Limit assertions use the Limits class with a message and a ceiling justified by the code.
- The test asserts the data outcome as well as the limits.
- The test was shown to fail on the old code where that was possible.
- Recursion and other automation on the same object were considered.
- Residual risk is stated, not omitted.

## Common mistakes

- **Fixing only the obvious loop.** A query hidden in a helper that a loop calls is the same defect.
- **Testing with one record.** Single-record tests pass on broken code. Always run a full chunk.
- **Asserting only that no exception occurred.** A path that quietly does nothing also throws no exception.
- **Measuring limits outside the start and stop block.** Setup DML then pollutes the count.
- **Replacing a loop query with a query that returns everything.** This swaps a query-count problem for a row-count problem.
- **Forgetting that limits are shared.** Your class may be fine alone and still fail when a flow and two triggers run in the same transaction.
- **Choosing a ceiling that always passes.** Set it close to the real number of operations so a regression trips it.
- **Putting callouts in synchronous trigger code.** Move them to an async job.

## Example prompts

- "Audit this Account trigger handler for SOQL and DML in loops and fix it with maps. Then write a 200-record test that checks the Limits class."
- "Our nightly integration fails with too many SOQL queries on Opportunity updates. Trace the entry points and rank the risks."
- "Review this batch class for unbounded queries and tell me which filters need to be selective."
- "Write a bulk proof test for this service method that asserts queries and DML statements stay under a ceiling."
- "This trigger calls a helper that queries inside a loop. Show me the refactor with a Set, a map and a single update."
