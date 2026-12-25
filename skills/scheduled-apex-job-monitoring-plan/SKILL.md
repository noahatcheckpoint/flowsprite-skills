---
name: scheduled-apex-job-monitoring-plan
description: "Use this skill to build and run a monitoring routine for scheduled and batch Apex jobs: an inventory with owners, failure alerts from finish methods, overlap guards and a written rerun procedure. Use it when jobs fail quietly, run twice at once or leave stale data."
license: MIT
metadata:
  title: "Scheduled Apex and Batch Job Monitoring Plan"
  category: "apex-code"
  author: "flowsprite"
  summary: "Set up a routine to monitor scheduled and batch Apex jobs so failures, stuck jobs and overlapping runs are caught and handled by a named owner."
  tags: "batch apex, schedulable, monitoring, error handling, async"
  version: "1.0"
  updated: "2026-12-25"
---
# Scheduled Apex and Batch Job Monitoring Plan

## When to use

- Users report stale data and nobody knows whether a nightly job ran, failed or is still running.
- A batch job started again before the previous run ended and records were processed twice or locked.
- A scheduled job was released months ago and the developer who wrote it has moved on.
- Failures only surface as generic exception emails that nobody reads.
- A job sits in a holding or queued state and no one knows who may abort or restart it.
- You are about to add a new scheduled or batch job and want it to join an operating routine from day one.

## What you need

Ask for these first. If something is missing, work with what exists and mark each assumption.

1. **Access to the org:** at least view access to the Apex Jobs and Scheduled Jobs pages in Setup, and permission to query job records.
2. **The Apex classes:** every class that implements the schedulable interface or the batch interface, plus any queueable classes they start.
3. **Business purpose:** what data each job refreshes and who is hurt when it is late.
4. **Owners:** a named person or team per job, and a backup.
5. **Current alerting:** exception email recipients, any custom log object, and any existing notification channel.
6. **Release process:** how a job is rescheduled after a deployment, since a deployment that touches a scheduled class can be blocked while jobs are pending.

## Process

**1. Build the inventory.** Query the scheduled job records (cron trigger and its detail) for every scheduled entry, and search the code base for classes implementing the schedulable or batch interfaces. Compare both lists. A class with no schedule may be started from a trigger or button; a schedule pointing at a retired class is clutter to remove.

Record per job: name, class, cron expression in plain words, time zone expectation, owner, backup, business purpose, expected runtime, expected record volume, batch size, and downstream jobs that depend on it.

**2. Measure the baseline.** Query the async job records for the last few weeks, filtered to batch and scheduled job types. Note typical duration (completed date minus created date), total items, and the count of errors. Write the normal range into the inventory. Without a baseline, "stuck" has no definition.

**3. Learn the platform rules that shape the plan.**
- A batch job with the default scope processes 200 records per execution; the maximum scope is 2000.
- Each execution of the batch work is its own transaction. A failure rolls back that chunk only, and earlier chunks stay committed.
- Up to five batch jobs can be queued or active at once. Further jobs go to the flex queue, which holds up to 100 jobs in a holding state.
- An org can hold up to 100 scheduled Apex jobs at one time.
- Instance variables in a batch class reset between chunks unless the class implements the stateful interface.
- A scheduled job that fails to start its work may show as completed on the schedule even when the batch it launched failed later, so monitor both the schedule and the batch record.

**4. Add failure logging in the finish method.** On entry, query the async job record for the current job id and read its status, error count, items processed and extended status. Then:
- Write a log row (custom object or platform event) with job name, id, status, counts, and start and end times.
- Send a notification only when the error count is above zero or the status is failed or aborted. A message on every success trains people to ignore it.
- Include in the message the job name, the owner, a short cause, and a pointer to the rerun procedure.
- Keep the notification code in its own try block so a mail failure cannot hide the original problem.

**5. Capture record-level errors.** In the execute method, use partial-success DML and inspect the save results, collecting failed record ids and messages into a stateful list. Write them to the log in the finish method. If the list could grow large, write to the log per chunk instead of holding it in memory. Without this step, a run with failed rows can still end with a completed status.

**6. Guard against overlap.** Choose a guard and document it.
- At the start of the scheduled execute method, query the async job records for the same class in a queued, preparing or processing state. If one is found, log a skipped run and exit without starting a second batch.
- Alternatively, store a lock flag in a custom setting or custom metadata-backed record, set it at start and clear it in the finish method. Add an expiry time so a crashed run cannot lock the job forever.
- Make the work itself safe to repeat: select records by a status or timestamp field the job updates, so a second run does not redo finished rows.
- Space cron schedules so the expected runtime plus a margin fits before the next start.

**7. Define stuck and late.** Using the baseline, set a threshold per job: for example, a job still processing well past its normal range, or a job in a holding state past a set time, or no completed run by a set hour. Decide who checks and how: a daily review of the Apex Jobs page, a scheduled report on the job records, or a watchdog scheduled class that queries the records and notifies the owner when a threshold is crossed. A watchdog needs its own owner and its own schedule entry in the inventory.

**8. Write the rerun procedure.** For each job, record:
- How to confirm the failure and its cause, from the log and the job record.
- Whether the job is safe to rerun in full, and if not, how to limit it to the failed records.
- The exact command to start it, such as running the batch with an explicit scope from the developer console in a controlled window, or rescheduling the class.
- How to abort a running or held job, and who is allowed to.
- What to check afterwards: counts, sample records, and downstream jobs.
- When to escalate and to whom.

**9. Test the monitoring.** In a sandbox, force a failure (bad data row, thrown exception), run the job, and confirm the log row, the notification, the guard against overlap and the rerun steps all work. In Apex tests, wrap the batch start between the start and stop test calls so it runs synchronously, and assert on the log output. Keep test volume within one chunk.

**10. Set the review rhythm.** Add a short routine: a daily glance at failed or aborted jobs, a weekly look at duration trends against the baseline, and a review of the inventory after every release that adds, renames or reschedules a job. Retire jobs nobody can justify.

## Output format

```
Async Job Monitoring Plan: [org or project]

Inventory
| Job | Class | Schedule | Owner / backup | Purpose | Normal runtime | Batch size | Depends on |

Baseline
| Job | Typical duration | Typical volume | Typical errors |

Alerting
| Job | Log location | Notification trigger | Recipient | Threshold for stuck/late |

Overlap protection
| Job | Guard type | Expiry or skip behavior |

Rerun procedures
| Job | Safe to rerun fully? | Start step | Abort step | Verify step | Escalation |

Gaps found
- [item, owner, due date]

Review rhythm
- Daily / weekly / after release
```

## Quality checklist

- Every scheduled and batch class is in the inventory with a named owner and a backup.
- Each job has a written baseline for runtime and volume.
- The finish method logs counts and status and notifies only on failure.
- Record-level failures are captured, not just chunk-level exceptions.
- An overlap guard exists and cannot lock a job permanently.
- Stuck and late thresholds are defined and someone is assigned to check them.
- The rerun procedure covers start, abort, verify and escalate.
- The monitoring was tested with a forced failure in a sandbox.
- The inventory is reviewed after every release that touches async code.

## Common mistakes

- **Trusting the schedule page alone.** The schedule can look healthy while the batch it launched failed.
- **Relying on default exception emails.** They go to whoever is configured, often nobody active.
- **Alerting on success.** The inbox fills and real failures are missed.
- **No owner.** A named team with no named person leaves the alert unread.
- **A lock flag with no expiry.** One crashed run blocks every later run.
- **Rerunning blindly.** A full rerun of a job that is not repeat-safe duplicates work or emails.
- **Ignoring state loss.** Counters kept in plain instance variables reset between chunks, so the finish method reports wrong totals.
- **Skipping the flex queue.** Held jobs wait silently when five batch jobs are already active.
- **Never retiring jobs.** Old schedules consume the scheduled job limit and add noise.

## Example prompts

- "Build an inventory of every scheduled and batch Apex job in this org, with owners and expected runtimes."
- "Add failure logging and an owner notification to the finish method of this batch class."
- "My nightly batch sometimes starts while the previous run is still going. Add an overlap guard that cannot lock forever."
- "Write a rerun procedure for the account rollup batch, including how to rerun only failed records."
- "Design a watchdog scheduled class that tells the owner when a job is stuck or did not run."
