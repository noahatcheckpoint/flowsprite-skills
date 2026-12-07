---
name: bulk-data-load-runbook
description: "Use when planning and running a large Salesforce data load or migration: ordering parent and child objects, mapping external IDs, controlling automation, loading in batches, and reconciling results with a rollback plan."
license: MIT
metadata:
  title: "Bulk Data Load Runbook"
  category: "data"
  author: "flowsprite"
  summary: "Plan and run a large data load: prep the file, order parent and child objects, test in a sandbox, load in batches, and verify results."
  tags: "data loading, external ids, bulk api, upsert, rollback"
  version: "1.0"
  updated: "2026-12-01"
---
# Bulk Data Load Runbook

## When to use

- You are loading or migrating a large number of records into Salesforce, from a legacy system, a spreadsheet export or another org.
- A previous load failed midway, left orphaned child records, or fired automation nobody expected.
- You need a repeatable plan that a second person can run in a sandbox first and then in production.
- You are choosing between insert, update and upsert, and need to decide how records will be matched.

For querying or exporting data, use a query skill. For fixing field values already in the org, use a data cleanup skill. This skill covers the end-to-end load: plan, rehearse, run, verify and roll back.

## What you need

Ask for these before building the plan. Mark anything unknown as an open question instead of guessing.

1. **Source files or systems**, with row counts per object and a note on who owns the data.
2. **Target objects and fields**, with API names, required fields, picklist values, record types and any validation rules.
3. **The relationship map**: which object looks up to or is a master-detail child of which.
4. **Matching keys**: the external ID field on each object, or the decision to create one.
5. **Automation inventory**: triggers, record-triggered flows, workflow rules, duplicate rules, assignment rules, email alerts and integrations that fire on these objects.
6. **Tooling**: Data Loader, the CLI, an ETL tool or a custom API client, and whether the Bulk API or the standard API will be used.
7. **A sandbox** with realistic volume if possible. A Partial Copy or Developer Pro sandbox holds limited data, so check storage before planning a full rehearsal.
8. **The load window**, the approver, and who can be reached if it goes wrong.

## Process

### 1. Inventory objects and order them parent first

List every object in the load. Draw the lookups and master-detail links between them. A child row cannot be inserted until the parent exists, so load parents before children. A typical order is Account, then Contact, then Opportunity, then child records such as line items, tasks and custom children.

- Watch for circular lookups. Break the cycle by loading one side without the reference, then updating it in a second pass.
- Master-detail children need the parent on insert. Lookup children can be filled in later.
- Users, queues, record types and other setup data must exist before any record that references them.
- Write the order down as a numbered list. This list is the spine of the runbook.

### 2. Map every object to an external ID

Create a custom text field marked External ID and Unique on each target object, holding the source system key. Then:

- Use upsert on that field so a rerun updates rows instead of creating duplicates.
- Reference parents by their external ID in child files (for example, the relationship column on the child pointing at the parent external ID) rather than by Salesforce record IDs, which you do not have until after the parent load.
- Make sure the source key is truly unique. Two rows with the same external ID in one file cause errors or unexpected merges.
- Treat external ID matching as case-sensitive or not according to the field setting, and confirm which before you load.

### 3. Prepare and profile the files

- Save files as UTF-8 CSV, one per object, one header row, columns named by field API name.
- Check required fields, lengths, picklist values and number formats against the target field definitions.
- Dates should be in ISO format. Datetimes should carry a UTC offset or be in UTC.
- Remove duplicates inside the file before loading. Decide how to match against records already in the org.
- Look up owners, record types and currencies by name and convert them to IDs or valid values before the load.
- Count the rows in each file and record the number. This is the baseline for reconciliation.

### 4. Decide what automation to bypass

Every trigger and flow on the object will run on every batch. Decide per item whether it should run.

- Keep automation that protects data integrity. Disable or bypass automation that sends emails, calls out to other systems, or recalculates data you are supplying anyway.
- Prefer a bypass switch, such as a custom permission or a hierarchy custom setting checked at the top of triggers and flow entry conditions, over deactivating automation by hand. It is easier to reverse.
- Assign the load to a dedicated integration user so the bypass and the audit trail are clear.
- Validation rules can be handled the same way, with a bypass condition. Never leave a bypass active after the load.
- Turn off or defer duplicate rules and assignment rules only if the plan says so, and note this in the runbook.
- If you need to set audit fields such as CreatedDate or OwnerId from the source, confirm that the org permits it before you rely on it.

### 5. Rehearse in a sandbox

- Load a sample, a few hundred rows per object, in the planned order using the planned tool and settings.
- Read the error file. Group errors by message and fix them at the source, not row by row.
- Spot-check parent-child links, owners, record types and picklist values in the UI.
- Time the sample and use it to estimate the full run.
- Repeat until the sample loads with only expected errors. Then run the full volume if the sandbox can hold it.

### 6. Choose batch size and mode

- With the Bulk API, data is processed in batches and jobs run asynchronously. Choose parallel mode by default, and serial mode when you see record lock errors on a shared parent.
- With the standard API in Data Loader, the default batch size is 200. Lower it if triggers or flows hit governor limits, since each batch is one transaction.
- Sort child files by parent key so rows for the same parent land in the same batch. This reduces lock contention.
- Large account-child loads under one parent can lock that parent. Spread them out or use serial mode.

### 7. Write the rollback plan before the real load

- Take a backup export of every object you will update, including the fields you will change. For inserts, the success file is your list of created IDs.
- Decide how you would undo: delete the inserted records using the saved success file, or restore updated values from the backup with an update.
- Know that deleted records sit in the Recycle Bin for a limited time, and a Hard Delete removes them for good. Do not use Hard Delete in a rollback unless that is the intent.
- Check that deleting parents will cascade to children, and plan the delete order as children first.
- Agree the go or no-go point: how many errors or what kind of error stops the run.

### 8. Run the production load

1. Announce the window and confirm the bypass is on.
2. Confirm the backup is saved.
3. Load objects in the planned order. Do not start the next object until the current one is reconciled.
4. After each job, save both the success file and the error file, named by object, date and job ID.
5. Fix and reload errors in a separate pass. Do not edit and rerun the whole file unless you are using upsert with external IDs.
6. Stop and apply the go or no-go rule if errors exceed the agreed limit.

### 9. Verify and reconcile

- Compare source row count, success count, error count and the record count in Salesforce for each object. They must add up.
- Run a query that counts records by external ID presence and by a load marker field, if you added one.
- Check that every child has its parent, using a query for children with a null parent lookup.
- Sample records in the UI and compare field values against the source.
- Review roll-up summaries, sharing rules and reports that depend on the data.

### 10. Close out

- Turn off the bypass and reactivate anything you disabled. Confirm in Setup that the state matches the pre-load inventory.
- Hand over the success and error files, the runbook with actual timings, and the list of rows that could not be loaded.
- Decide whether the external ID fields stay for later syncs.

## Output format

```
Load plan: [name, objects, owner, window]
Load order:
1. [Object] - source rows [n] - key [external ID field] - mode [insert/upsert]
2. ...
Automation decisions: [item - keep / bypass / disable - how it is switched]
Rehearsal: [sandbox, sample size, errors found, fixes made]
Batch settings: [tool, API, batch size, parallel or serial]
Rollback: [backup location, undo method, go/no-go rule]
Run log: [object - job - success - errors - files saved]
Reconciliation: [object - source - loaded - failed - org count - match yes/no]
Open items: [questions, risks, rows not loaded]
```

## Quality checklist

- Objects are listed parent first, with circular references handled.
- Every object has an external ID, and child files reference parents by it.
- Source files are deduplicated, typed correctly and have recorded row counts.
- Each piece of automation has a decision and a reversible switch.
- A sandbox rehearsal ran with the same tool and settings as production.
- A backup and a rollback method exist before the first production row loads.
- Success and error files are saved for every job.
- Counts reconcile per object, and orphan checks were run.
- Bypasses are removed and the automation state is confirmed after the load.

## Common mistakes

- **Loading children before parents.** The rows fail with missing reference errors, or the relationship is silently left empty.
- **Using record IDs from the sandbox in production.** IDs differ between orgs. Use external IDs.
- **Skipping the automation review.** A flow that emails customers on record creation will do so for every loaded row.
- **Leaving a bypass on.** Validation and automation stay off for normal users. Add the removal step to the runbook.
- **No backup before updates.** An update load cannot be undone without the old values.
- **Rerunning an insert after a partial failure.** This creates duplicates. Use upsert, or load only the error file.
- **Ignoring record lock errors.** Many children on one parent in parallel batches lock the parent. Sort the file or switch to serial mode.
- **Trusting the job status alone.** A completed job can still hold failed rows. Read the error file and reconcile counts.
- **Forgetting storage and API limits.** A large load can exhaust data storage or the daily API allowance. Check both beforehand.

## Example prompts

- "Plan a load of 400,000 accounts, contacts and opportunities from our old CRM, with external IDs and a rollback plan."
- "Our contact load failed halfway with UNABLE_TO_LOCK_ROW errors. How should we reload the rest?"
- "Which automation should I bypass while loading historical opportunities, and how do I switch it back on safely?"
- "Build a reconciliation checklist for a migration that loads five related custom objects."
- "Write the runbook for a sandbox rehearsal before we load cases and case comments into production."
