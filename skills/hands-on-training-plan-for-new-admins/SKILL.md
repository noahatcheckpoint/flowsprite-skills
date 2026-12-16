---
name: hands-on-training-plan-for-new-admins
description: "Use when onboarding new Salesforce admins or developers and you need a written, role-based learning plan with sandbox exercises, pass conditions and mentor sign-off before production access is granted."
license: MIT
metadata:
  title: "Role-Based Learning Plan for a New Salesforce Team"
  category: "admin-config"
  author: "flowsprite"
  summary: "Build a structured, hands-on learning plan that maps team roles to sandbox exercises and practical checkpoints."
  tags: "onboarding, training, sandbox, roles"
  version: "1.0"
  updated: "2026-12-16"
---
# Role-Based Learning Plan for a New Salesforce Team

## When to use

- A new admin or developer is joining and learning is happening ad hoc, through shadowing and chat messages.
- The team has no written link between a person's role and the tasks they will own in the org.
- Production access is granted on day one, with no checkpoint showing the person can work safely.
- Several people join in the same period and need the same baseline, delivered the same way.
- A team lead wants a repeatable onboarding process that survives staff changes.

## What you need

Ask for these before drafting. If something is missing, draft the plan anyway and list the assumption you made.

1. **Team roles:** every role on the team, such as configuration admin, developer, release manager, data steward or integration owner.
2. **Core tasks per role:** the recurring work each role owns in this org, in business terms (for example "add a field and expose it on the right layouts", "fix a failing Flow", "load a corrected data file").
3. **Sandbox situation:** which sandbox types are available (Developer, Developer Pro, Partial Copy or full), how often they refresh, and whether sample data exists.
4. **Mentors:** who reviews each track, and how much review time they can give each week.
5. **Access model:** how production access is granted today, whether through profiles or Permission Sets, and who approves it.
6. **Org conventions:** naming standards, deployment path, and any rules about bypassing automation.

## Process

### 1. List the roles and the tasks they own

Write a short table: role, then the five to eight tasks that role performs most often or where a mistake costs the most. Pull these from real tickets, recent change requests and the incident history, not from a generic syllabus. Mark each task as routine, risky or rare so you can order them later.

### 2. Define a shared foundation track

Some skills apply to everyone. Typical contents:

- Navigating Setup and finding the org's object model.
- How the org's security layers combine: OWD, roles, sharing, profiles, Permission Sets and FLS.
- How to read Setup Audit Trail and Flow Trigger Explorer to see what changed and what runs on a save.
- How to create a change in a sandbox, test it and move it through the team's deployment path.

Keep the foundation short. Anything role-specific belongs in a role track.

### 3. Build one sandbox exercise per task

For each task, write an exercise that mirrors the real work. Every exercise needs:

- **Scenario:** two or three sentences in business language, as a stakeholder would phrase the request.
- **Starting state:** what exists in the sandbox, and any seed data to load first.
- **Deliverable:** the exact change the person must produce.
- **Pass condition:** an observable result that a mentor can verify without guessing. Examples: "a user with the sales profile can see the field but cannot edit it", "the Flow runs on a bulk update of 200 records without an error", "the Apex test class passes and covers the new branch".
- **Trap:** one realistic complication, such as an existing validation rule, a Flow that already updates the same field, or a user without field access.

Write pass conditions as checks, not as opinions. If the mentor cannot verify it by looking at the sandbox, rewrite it.

### 4. Order the exercises

Sequence each track from routine to risky. Early exercises build confidence with low-impact changes. Later ones cover deployments, data changes and automation that touches many records. Place rare tasks last, and mark them as "walk through with mentor" if a safe exercise is not practical.

### 5. Prepare the sandbox

- Use a sandbox that is refreshed or reset before each cohort, so everyone starts from the same state.
- Confirm that sample data contains no real customer personal data. If the sandbox copy holds production data, mask it or use a Developer sandbox, which copies metadata only.
- Give each person a named user with the Permission Sets for their track, not a shared login.
- Store the exercise sheets where the whole team can reach them.

### 6. Set the review routine

Each exercise gets a mentor review. The mentor checks the pass condition, then asks the person to explain what they changed and what could go wrong. Record the outcome as passed, passed with notes, or repeat. A repeat is a normal result and not a failure of the person.

### 7. Define sign-off checkpoints and the access gate

Group the exercises into two or three checkpoints, for example "foundation complete", "role core tasks complete" and "ready for production changes". Tie access to them:

- After foundation: read access in production where the role needs it.
- After role core tasks: the Permission Sets the role actually uses, assigned by the person who holds Assign Permission Sets.
- Elevated rights such as Modify All Data, Customize Application or Author Apex are granted last, only if the role needs them, and with a named approver.

Do not grant production access first and plan to train afterward. Grant it after the checkpoint is recorded.

### 8. Record completion

Keep one tracker per person: exercise, date, reviewer, result, notes. The access request refers to the tracker entry for the checkpoint. Review the tracker with the team lead at the end of each cohort.

### 9. Maintain the plan

After each cohort, ask the new people and the mentors which exercises were unclear or out of date. Update the plan when the org changes, such as a new object, a retired Flow or a changed deployment path. Give the plan an owner and a review date.

## Output format

```
Plan name: [team or org]   Owner: [name or role]   Review date: [date]

Roles and core tasks:
| Role | Task | Frequency | Risk |

Foundation track:
| # | Exercise | Pass condition |

Role track: [role]
| # | Scenario | Starting state | Deliverable | Pass condition | Trap | Mentor |

Checkpoints and access gates:
| Checkpoint | Exercises required | Access granted | Approver |

Sandbox setup: [sandbox type, refresh timing, data, user setup]
Tracker template: [columns]
Assumptions: [what was missing and what you assumed]
```

## Quality checklist

- Every role on the team has a track, and every task in it comes from real work in this org.
- Each exercise has a scenario, a starting state, a deliverable, a pass condition and a trap.
- Every pass condition can be verified by looking at the sandbox.
- Exercises are ordered from routine to risky.
- The sandbox holds no real personal data, and each person has a named user.
- Production access is tied to a recorded checkpoint, with a named approver.
- Elevated permissions are granted last and only where the role needs them.
- The plan has an owner and a review date.

## Common mistakes

- **Generic syllabus.** A list of Salesforce topics does not prepare someone for the tasks they will own. Start from the role's real tickets.
- **Pass conditions like "understands Flows".** Nobody can verify that. Use a check such as "the Flow handles a bulk update without an error".
- **No trap.** Exercises that only work on a clean path miss the real difficulty, which is existing automation and security interacting with the change.
- **Access before sign-off.** Once access is granted, the checkpoint loses its purpose. Record completion first.
- **Mentor review skipped under time pressure.** Without the conversation, a passed exercise only shows that the steps were copied. Reserve review time in advance.
- **A plan that is never updated.** Exercises that refer to retired objects or old deployment steps teach the wrong habits.

## Example prompts

- "Build a learning plan for two new admins and one new developer joining our Sales Cloud team."
- "Write sandbox exercises with pass conditions for the tasks our release manager owns."
- "Turn our onboarding checklist into role tracks with checkpoints that gate production access."
- "Which Permission Sets should a new admin receive after each checkpoint?"
- "Review this onboarding plan and rewrite the pass conditions so a mentor can verify them."

## Sources
Inspiration only, not evidence or endorsement.
- Post by @SalesforceDevs: https://x.com/SalesforceDevs/status/2132918965559329233
