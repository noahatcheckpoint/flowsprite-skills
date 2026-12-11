---
name: sharing-model-change-impact-analysis
description: "Use before changing org-wide defaults, the role hierarchy or sharing rules, to compare who gains or loses record access, test the change in a sandbox, plan the recalculation window and prepare a rollback."
license: MIT
metadata:
  title: "Sharing Model Change Impact Analysis"
  category: "security-access"
  author: "flowsprite"
  summary: "Assess who gains or loses record access before changing org-wide defaults, role hierarchy or sharing rules, and plan the recalculation window."
  tags: "sharing, org-wide defaults, role hierarchy, sharing rules, access"
  version: "1.0"
  updated: "2026-12-08"
---
# Sharing Model Change Impact Analysis

## When to use

- Before tightening or loosening an org-wide default (OWD) on any standard or custom object.
- Before adding, removing or restructuring roles, or turning Grant Access Using Hierarchies on or off for a custom object.
- Before creating, editing or deleting owner-based or criteria-based sharing rules, or changing the groups they target.
- When a stakeholder asks "who will see these records after the change?" and nobody can answer with evidence.
- When planning a change window for an org with large data volumes, where sharing recalculation may run for a long time.

## What you need

Ask for these first. If something is missing, say which part of the analysis is weaker as a result.

1. **The proposed change, in writing:** object, current and target OWD (internal and external), role or rule changes, and the business reason.
2. **Read access to setup:** sharing settings, the role hierarchy, public groups, queues, sharing rules and territory settings if used. Exports are fine.
3. **A sandbox that holds realistic data:** a full or Partial Copy sandbox is best. A Developer Pro sandbox holds too little data to show real access patterns.
4. **Sample users:** at least one real or test user per role and per persona, including an external or community user if the object is shared externally.
5. **Sample records:** a set per object that covers different owners, different roles, different record types and records tied to parent accounts.
6. **Constraints:** change windows, data volume per object, and any automation or integrations that depend on record visibility.

## Process

### 1. Snapshot the current state

Before touching anything, record:

- OWD for every object in scope, internal and external.
- The role hierarchy as a tree, with the user count in each role.
- Every sharing rule on the objects in scope: type, source, target, access level.
- Public groups and queues used as sharing targets, and who belongs to them.
- Whether Grant Access Using Hierarchies is on for each custom object.
- Profile and Permission Sets settings that bypass sharing: View All Records, Modify All Records, View All Data and Modify All Data on the object or system level.

Save this as the "before" baseline. It is also your rollback specification.

### 2. Map the access paths for each object

Record access comes from several layered sources: ownership, role hierarchy, OWD, sharing rules, manual shares, team access, implicit sharing from parent and child accounts, and the bypass permissions listed above. For each object, list which of these paths currently give access to each sample user. Then mark which paths your change touches. A change to one path is often masked by another, so you need the full list to predict the effect.

### 3. Predict the impact on paper

For each sample user, write one of: gains access, loses access, or no change, and say why. Pay special attention to:

- **Tightening an OWD:** users who currently see records only through the default will lose them unless a rule, the hierarchy or a bypass permission covers them. Check child objects that are controlled by the parent, because their visibility follows.
- **Loosening an OWD:** every internal user may gain access. Check whether sensitive fields rely on record visibility rather than FLS.
- **Role moves:** users and their subordinates change what they inherit. Check owners of records whose visibility came through the old position.
- **Rule changes:** a deleted rule removes its grants. An edited rule can both add and remove.
- **External users:** the external default is separate from the internal one. On the platform, the external default cannot be set wider than the internal default.

### 4. Record a test matrix

Build a table with rows of sample users and columns of sample records. Fill in what each user can see and edit today. In the sandbox, use the "login as" function or run SOQL as the user, and confirm the baseline matches your paper prediction before the change. Differences at this stage mean you have misunderstood an access path, so fix the model first.

### 5. Apply the change in the sandbox and compare

Make the exact change you plan for production, in the same order. Wait for the sharing recalculation to finish, which you can watch in the background jobs view and the sharing status in Setup. Then rerun the matrix as the same users and record the "after" values. Mark every cell that changed and compare against the paper prediction. Investigate each surprise before moving on.

Also exercise the things that depend on visibility: list views, reports, dashboards, flows that run in user context, Apex that uses USER_MODE or the with sharing keyword, and integration users. Record anything that errors or returns fewer rows.

### 6. Estimate the recalculation window

Sharing recalculation work grows with the number of records and the number of rules and hierarchy levels involved. Use the sandbox run as a rough guide, but remember sandbox hardware and load differ from production. While a recalculation runs, some changes in the same area are blocked or queued, and new sharing rules or group membership changes may be delayed. Plan on these points:

- Do not stack several sharing changes in the same window unless you have tested them together.
- Check whether deferred sharing calculation is enabled for the org and appropriate here, so you can make bulk group or role changes first and then run one recalculation.
- Pause or avoid large data loads and heavy integrations during the window.
- Tell users that access may look inconsistent until the job completes.

### 7. Write the rollback

A rollback is a tested, ordered list of steps that restores the "before" snapshot. Reversing an OWD change triggers another recalculation, so the rollback has a cost and duration of its own. Rehearse it in the sandbox. State the decision point: who decides to roll back, on what evidence, and by what time in the window.

### 8. Schedule and communicate

Pick an off-hours window with a buffer for both the change and a possible rollback. Notify the business owners of affected teams in advance, with a plain-language description of who gains or loses access. Assign someone to verify the production matrix after the job finishes, using the same sample users or equivalent test accounts.

## Output format

```
Change summary: [object, current vs target, reason]
Baseline snapshot: [OWD, roles, rules, groups, bypass permissions]

Access paths touched: [list per object]

Before and after matrix
| User (role/persona) | Record set | Before | After | Reason |

Surprises found in sandbox: [what, cause, decision]
Dependent items tested: [reports, flows, Apex, integrations, external users]

Recalculation plan
- Expected scope: [objects, record volume]
- Sandbox duration observed: [value, caveats]
- Window: [date, start, end, buffer]
- Freeze list: [loads, integrations, other setup changes]

Rollback
- Trigger and decision owner:
- Steps in order:
- Rehearsed in sandbox: [yes/no]

Communication: [who is told, when, what]
Post-change verification: [who, which users, which records]
```

## Quality checklist

- A written baseline exists for OWD, roles, rules, groups and bypass permissions.
- Every sample user maps to a real role and persona, including external users where relevant.
- The paper prediction was compared with the sandbox result and every mismatch was explained.
- Parent-controlled child objects and implicit sharing were considered.
- Users with View All, Modify All, View All Data or Modify All Data were identified, since sharing changes do not affect them.
- Dependent automation, reports and integrations were exercised under the changed access.
- The rollback was rehearsed and itself has a duration estimate.
- The window has a buffer, a freeze list and a named decision owner.

## Common mistakes

- **Judging impact from the sharing screens alone.** Bypass permissions, manual shares and team access change the real result.
- **Testing in a sandbox with almost no data.** A small sandbox hides both access surprises and recalculation time.
- **Forgetting the external default.** Internal and external defaults are set separately, and the external one cannot be set wider than the internal one.
- **Assuming a rollback is instant.** Reversing the setting starts another recalculation.
- **Combining many sharing changes in one window.** If something goes wrong, you cannot tell which change caused it.
- **Skipping dependent automation.** A flow, report or Apex class that depends on seeing records may fail quietly or return partial results.
- **Testing only as an admin.** Admins often bypass sharing, so the test proves nothing about ordinary users.
- **Not telling the business.** People who lose access find out through a support ticket instead of a notice.

## Example prompts

- "We want to change Account OWD from Public Read/Write to Private. Work out who loses access and plan the change window."
- "Here is our role hierarchy and sharing rule export. Tell me what changes if we merge two regional roles."
- "Build a before and after test matrix for Opportunity before we remove a criteria-based sharing rule."
- "Estimate the risks of recalculation for a large object and write a rollback plan we can rehearse in a Partial Copy sandbox."
- "Review this proposed sharing change and list which users, reports and flows I should test."
