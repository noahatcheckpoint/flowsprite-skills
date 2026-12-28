---
name: lead-assignment-rule-design-and-test
description: "Use when designing or cleaning up Salesforce lead or case assignment rules. It covers a routing requirements table, ordered entries, a catch-all queue, one test record per branch, and sandbox verification before activation."
license: MIT
metadata:
  title: "Lead Assignment Rule Design and Test"
  category: "revops-reporting"
  author: "flowsprite"
  summary: "Design lead or case assignment rules with ordered entries, a fallback owner and test records that prove each branch routes correctly."
  tags: "assignment rules, lead routing, queues, testing, fallback owner"
  version: "1.0"
  updated: "2026-12-28"
---
# Lead Assignment Rule Design and Test

## When to use

Use this skill when you are building a new lead or case assignment rule, when an existing rule has grown by accretion and records land with the wrong owner, or when records end up owned by nobody useful because no entry matched. It also fits a territory or segment change that forces a re-order of entries, and a handover where the routing logic exists only in one person's head.

It applies to the assignment rules available for leads and cases. It does not cover opportunity routing, round-robin built in Flow, or territory management; those can sit beside it, but the rule set here is the first layer of routing.

## What you need

- Access to Setup with permission to manage assignment rules, plus a sandbox that holds a recent copy of the configuration.
- The business routing requirements in plain language: who should own what, and why.
- A list of the fields the rule will read, with their real API names, picklist values and whether users can leave them blank.
- The users, queues and public groups that can own records, and confirmation that each target is active. A queue must list the object (lead or case) as a supported object, or it cannot be chosen.
- Knowledge of how records enter: web forms, manual entry, imports, API integrations, email-to-case. Each channel may or may not trigger the rule.
- A named person who owns the catch-all queue and will actually watch it.
- Email templates for notifications, if the rule should notify the new owner.

## Process

1. **Write the requirements as a table first.** Columns: branch name, condition in words, owner or queue, notification needed, and business reason. One row per intended outcome. Do not open Setup until the table exists. Mark rows where two conditions could both be true for the same record; those are the overlaps you must resolve.

2. **Decide the priority of overlapping rows.** For every overlap, state which row wins. A record is routed by the first entry whose criteria it meets, and evaluation stops there. So the order of entries is the logic. Write the winning order into the table as a sequence number.

3. **Order entries from most specific to least specific.** Narrow, multi-condition entries go first (for example a country plus a product interest plus a size band). Broad single-condition entries follow. A broad entry placed early will swallow records meant for narrow entries below it, and the narrow entries will never fire.

4. **Define each entry's criteria precisely.** Choose either field-based criteria or a formula. Prefer field criteria when they are enough, because they are easier for the next admin to read. Use a formula only when you need logic such as combining blank checks with ISPICKVAL tests. Account for blanks: a record with an empty country will not match an entry that requires a country value, so decide where blanks should go. Watch for picklist values that were renamed or retired, and for free-text fields where spelling varies.

5. **Pick the assignee for each entry.** Use a queue when several people share the work, and a single user only when one person truly owns the branch. Avoid assigning to a user who may be deactivated or on leave; a queue is more durable. Set the email template for notification where the new owner needs to know.

6. **Add a final catch-all entry.** Make it the last entry with criteria that every record meets (a formula that always evaluates true, or a criterion on a field that is always populated). Point it at a dedicated review queue with a named owner. If no entry matches, the record falls to the default owner configured for the object, which is often a person who never expected it. The catch-all makes that outcome visible and deliberate. Also check the default lead owner or default case owner settings, and set them sensibly as a second safety net.

7. **Build test records, one per branch.** For each table row, define a record whose field values satisfy that row and fail every row above it. Add extra records for the edges: blank values, unexpected picklist values, values at a boundary, and one record meant to hit the catch-all. Give them recognizable names so they can be found and removed.

8. **Test in a sandbox.** Create each test record with the option to run active assignment rules enabled (the checkbox on the edit page, or the matching setting on the API or import path). Records created without that option are not routed by the rule, which is a common reason a test appears to fail. Record the owner each one received and compare it with the table.

9. **Check notifications.** Confirm the intended email went out for branches that use a template, and that branches with no notification stayed quiet. Check that the sender and template merge fields render with real data.

10. **Check each entry channel.** Repeat a small number of tests through the web form path, an import, and the API path your integrations use. Confirm each either triggers the rule or explicitly assigns an owner.

11. **Fix, re-order and retest.** When a test lands in the wrong place, find the earlier entry that caught it, then narrow that entry or move it down. After any change, rerun the whole set, not just the failing record, because reordering shifts other branches.

12. **Activate deliberately.** Only one assignment rule per object is active at a time, so activating a new rule deactivates the current one. Deploy the rule through your normal release path, activate it in production at a quiet time, and run a short smoke test with one or two records. Keep the previous rule version so you can reactivate it.

13. **Document and schedule review.** Store the final table next to the rule, with the date and the owner of the catch-all queue. Review the queue regularly; a growing catch-all queue means the rule no longer reflects the business.

## Output format

Deliver three things:

1. **Routing table**: branch, condition, assignee, notification, priority sequence, reason.
2. **Rule entry list**: entries in final order, each with its criteria (fields and values, or formula text), assignee and template.
3. **Test log**: one line per test record with input values, expected owner, actual owner, notification result and pass or fail, plus a short note of any change made after a failure.

Close with a brief activation note: the sandbox it was verified in, the date, the catch-all owner and the rollback step.

## Quality checklist

- Every routing requirement appears in the table and maps to exactly one entry.
- Entries run from most specific to least specific, and overlaps have a stated winner.
- The last entry matches every record and sends it to a monitored queue.
- The default owner setting for the object has been reviewed.
- Blank and unexpected values have a defined destination.
- Every assignee is active, and every queue supports the object.
- At least one test record exists per branch, plus edge cases and a catch-all case.
- Tests were created with assignment rules enabled, and results were compared with the table.
- Notification behavior was verified for branches that use templates.
- Each entry channel (form, import, API, email) was checked.
- The previous rule is retained for rollback, and the documentation names an owner.

## Common mistakes

- **Broad entry first.** A general entry near the top captures records meant for specific branches. Re-order before changing criteria.
- **No catch-all.** Unmatched records go to the default owner and are noticed late, if ever.
- **Assigning to individuals.** When that person leaves or is deactivated, records stall. Use queues for shared branches.
- **Ignoring blanks.** Criteria on empty fields silently fail to match. Define where blanks go.
- **Testing only the happy path.** Passing one record per branch is the minimum; edge values reveal gaps.
- **Forgetting to enable the rule on creation.** The record is saved but not routed, and the test is misread as a rule failure.
- **Fixing one entry and not retesting everything.** Changes ripple down the order.
- **Hard-coding values that change.** Picklist renames and new regions break exact-match criteria; review them when the picklists change.
- **Activating without a rollback.** Keep the previous rule so you can restore routing quickly.
- **Leaving the catch-all unwatched.** A queue nobody opens is the same as having no owner.

## Example prompts

- "Help me turn our lead routing requirements into an ordered assignment rule with a catch-all queue and a test plan."
- "Review this list of assignment rule entries and tell me which ones overlap, which will never fire, and how to re-order them."
- "Design the test records I need to prove every branch of our case assignment rule routes correctly in a sandbox."
- "Our web-to-lead records are landing with the default owner. Walk me through finding out why and fixing the rule."
- "Write the documentation table for our lead routing rule so the next admin can maintain it."
