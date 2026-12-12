---
name: restart-stalled-security-model-project
description: "Use when you inherit a stalled profile to permission set or permission set group migration and need to re-baseline the current state, define a small scope, and ship a first reversible release for one persona."
license: MIT
metadata:
  title: "Restarting a Stalled Security Model Project"
  category: "security-access"
  author: "flowsprite"
  summary: "A process to re-baseline an abandoned access clean-up, define scope, and ship it in small reversible increments."
  tags: "permission set groups, security model, migration, change management"
  version: "1.0"
  updated: "2026-12-10"
---
# Restarting a Stalled Security Model Project

## When to use

- You inherited a profile to permission set (or permission set group) migration and nobody can say what is finished.
- A security clean-up stopped months ago and the documentation no longer matches the org.
- The original plan tried to convert every profile at once and never got a first release out.
- A new audit, reorg or leadership request has revived an old access project and you need a credible restart plan.
- You need to turn a vague "fix security" goal into a backlog that a small team can deliver in steps.

## What you need

Ask for these first. If some are missing, proceed with what exists and state what could not be confirmed.

1. **Read access to setup metadata:** the ability to query PermissionSet, PermissionSetAssignment, ObjectPermissions, FieldPermissions and User, or exports of the same. Metadata retrieved through the CLI also works.
2. **Any old project material:** the original plan, spreadsheets, tickets, chat notes, and the naming conventions used for permission sets that were already built.
3. **A sandbox:** a Partial Copy or full sandbox with realistic data and users. A Developer Pro sandbox is acceptable for configuration tests when data volume is small.
4. **Business owners:** one named person per team who can confirm what the team really needs.
5. **Constraints:** change windows, compliance deadlines, and any teams that must not be disturbed in the near term.

## Process

### 1. Freeze and capture the baseline

Before changing anything, take a dated snapshot of the current state. Export:

- Every profile with its user count.
- Every permission set and permission set group, with component sets, muting sets and assignment counts.
- All assignments, including expiration dates where used.
- Object and field permissions for the sensitive objects.
- The list of active users by profile and role, with integration and service users marked.

Store the snapshot in version control or a shared folder. Every later comparison is made against it, and it is your rollback reference.

### 2. Mark what is migrated and what is not

Build a status table, one row per profile and one row per persona. For each, record whether its permissions have been rebuilt as permission sets, whether those sets are bundled in a group, whether users are assigned, and whether the profile has been stripped back. Use the labels Done, Partial, Not started and Unknown. Do not guess: if you cannot verify a row from the exports, mark it Unknown and put a verification task in the backlog.

Watch for these leftovers of an abandoned project:

- Permission sets that were built but never assigned.
- Assignments made directly to users that duplicate a group they also hold.
- Sets with unclear names, or duplicates built by different people.
- Muting permission sets that no longer sit in any group.
- Profiles that were partly stripped, leaving users with missing access that someone patched with ad hoc grants.

### 3. Decide the scope

Write a one-paragraph scope statement. Name the objects, personas and permission types that are in scope, and list what is explicitly out of scope for now. Keep the end goal visible, but do not let it define the first release. A common safe boundary is: access to objects, fields and system permissions, but not sharing rules or role hierarchy redesign, unless those are the actual risk.

### 4. Rank the remaining backlog

List each remaining item (a persona to migrate, a high-risk grant to remove, a duplicate set to retire). Score each on:

- **Risk of leaving it:** does it grant Modify All Data, View All Data, Author Apex, Manage Users, or wide access to sensitive fields?
- **Blast radius of changing it:** how many users, and how critical is their daily work?
- **Effort and clarity:** is the target access already well understood?

Do the high-risk, low-blast-radius items first. Large, well-understood but risky personas come later, once the method has been proven.

### 5. Pick one persona group for the first iteration

Choose a single persona with a small user count, a willing business owner and a clear job function. Define its target: the permission sets, the group that bundles them, and the profile it will move toward (for example, a minimal profile such as Minimum Access - Salesforce). Write down the expected difference between the current effective access and the target access, permission by permission.

### 6. Build, then assign alongside

1. Build or repair the permission sets and the group in the sandbox.
2. Assign the group to the pilot users while they keep their current profile, so nothing is taken away yet.
3. Compare effective access before and after for each test user. Any permission lost or gained that was not intended is a defect.
4. Only after the comparison is clean, strip the matching permissions from the profile, or switch the users to the minimal profile, as a separate step.

Remember that a muting permission set only removes access granted within its own group. It does not remove what comes from the profile or from sets assigned outside the group.

### 7. Verify with test users

For the persona, write a short script of real tasks: open and edit records, run key reports, use key automation, load a record through the API if that is part of the job. Run the script with a test user in the sandbox, and then with a small number of real pilot users. Record pass or fail per task. A failed task blocks the release.

### 8. Deploy and keep a way back

Deploy in a change window using the usual metadata process. Before deploying, write the rollback: which assignments to remove, which profile settings to restore from the baseline snapshot. Keep the old profile settings intact for one full business cycle before the final strip, so reversal is a configuration change, not a rebuild.

### 9. Log and repeat

After each release, update the status table, record what was found, and re-export the affected data as a new snapshot. Review the backlog ranking and pick the next persona. Share a short note with stakeholders after every iteration so the project stays visible and does not stall again.

## Output format

```
Baseline: [date of snapshot, where it is stored, what it covers]

Current state
| Profile or persona | Sets built | Group built | Users assigned | Profile stripped | Status |

Scope
In: [...]
Out for now: [...]

Prioritized backlog
| # | Item | Risk if left | Blast radius | Effort | Order |

Iteration 1
Persona: [name, user count, business owner]
Target: [sets, group, profile]
Access differences expected: [list]
Test script: [tasks and results]
Deployment: [window, steps]
Rollback: [steps]

Results log
| Date | Release | Result | Defects | Next action |

Unknowns: [items that could not be verified]
```

## Quality checklist

- A dated baseline snapshot exists before the first change.
- Every row in the status table is Done, Partial, Not started or Unknown, with no guesses.
- The scope statement lists what is out of scope.
- The first release covers one persona only.
- Pilot users were given the group alongside their profile before anything was removed.
- Effective access was compared before and after for each test user.
- Rollback steps are written and use the baseline snapshot.
- Integration, service and inactive users were reviewed separately.
- Results are logged and the backlog was re-ranked afterward.

## Common mistakes

- **Restarting with the full plan.** Reviving the original all-profiles scope recreates the conditions that caused the stall. Ship one persona first.
- **Trusting the old documentation.** Old notes describe intent, not the org. Verify against fresh exports.
- **Stripping the profile first.** Removing profile permissions before the replacement is assigned breaks work for real users.
- **Skipping muting checks.** Muting is scoped to its group, so a muted permission can still arrive from elsewhere.
- **Forgetting direct assignments.** Users with old direct assignments may keep access you thought was removed, or lose access that was never documented.
- **No business owner.** Without someone to confirm needs, every change turns into a debate and the project stalls again.
- **Skipping the log.** Without a results log, the next person to inherit the project starts from nothing.

## Example prompts

- "We inherited a half-finished profile to permission set migration. Help me build a baseline and a status table from these exports."
- "Rank the remaining items in our access clean-up by risk and blast radius, and pick a first persona to migrate."
- "Write the test script and rollback plan for moving our support team to a permission set group."
- "Our security project stalled last year. Draft a scope statement and a small first release that we can ship in one change window."
- "Compare these two exports of PermissionSetAssignment and tell me what changed since the original migration plan."

## Sources
Inspiration only, not evidence or endorsement.
- Post by @SalesforceBen: https://x.com/SalesforceBen/status/2130218432624734548
