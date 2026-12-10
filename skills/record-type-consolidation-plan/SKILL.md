---
name: record-type-consolidation-plan
description: "Use when an object has overlapping record types and you need a reviewed plan to merge or retire them. It covers inventory, dependency search, old-to-new mapping, batched data migration, access changes, deactivation and rollback."
license: MIT
metadata:
  title: "Record Type Consolidation Plan"
  category: "admin-config"
  author: "flowsprite"
  summary: "Step-by-step process to merge or retire record types and page layouts without breaking automation, reports, or user access."
  tags: "record types, page layouts, cleanup, migration"
  version: "1.0"
  updated: "2026-12-07"
---
# Record Type Consolidation Plan

## When to use

- An object has many record types that differ only slightly, and layouts and picklist values are hard to maintain.
- Users pick the wrong record type because the choices are unclear.
- A flow, Apex class, validation rule or report branches on a record type and nobody knows whether it is still needed.
- You are preparing a clean-up before a migration, a redesign, or a new automation project.
- A record type is believed to be unused and you need evidence before retiring it.

## What you need

Ask for these first. If something is missing, continue and list the assumption you made.

1. **Object and scope:** which object, and whether every record type is a candidate or only some.
2. **Target design:** the record types that should remain, or permission to propose them.
3. **Access to metadata:** the ability to view flows, Apex, validation rules, reports, profiles and Permission Sets in a sandbox and in production.
4. **Data volume:** a rough record count for the object, and whether a data load tool or an Apex batch is available.
5. **Integrations:** external systems, import files and web forms that set the record type on create.
6. **Change window and owners:** who approves, who tests, and when users can be affected.

## Process

### 1. Build the inventory

For each record type list the developer name, label, active state, business process (for objects that have one, such as Opportunity, Case and Lead), assigned page layout, and the picklist values it enables. Get usage with SOQL grouped by `RecordTypeId`, and also by `IsClosed` or a similar status field where it exists. Add the most recent `CreatedDate` and `LastModifiedDate` per record type, so you can tell whether a type is still used for new work.

Records already in a record type keep working after the type is made inactive, but users can no longer pick it for new records.

### 2. Search for every reference

Record types are referenced in many places. Check each one and record what you find, even when the answer is none:

- **Flows:** decision elements, Get Records filters, and assignments that set the record type. Use Flow Trigger Explorer to see which flows fire on the object.
- **Apex:** search for `RecordTypeId`, the record type developer name as a string, and describe calls that look up record types by name. Check test classes too, since they often create records with a specific type.
- **Validation rules:** formulas that test the record type by developer name or by `RecordTypeId`.
- **Formula fields, assignment rules and escalation rules:** criteria that mention the type.
- **Reports and dashboards:** filters and groupings on record type.
- **Profiles and Permission Sets:** record type assignments and the default for each.
- **Page layouts, Lightning pages and Dynamic Forms:** visibility rules based on record type.
- **Email templates, list views, sharing rules and approval processes:** any criteria on record type.
- **Integrations and import files:** anything that sends a record type ID or name.

Use `MetadataComponentDependency` where it helps, but do not rely on it alone. Text inside formulas and Apex can be missed, so also search the retrieved metadata files.

### 3. Map old to new

Create a mapping table with one row per old record type. For each row decide: merge into which target, keep as is, or retire. Then compare picklists:

- List the picklist values enabled on each old type and on the target.
- Any value on an old type that is missing from the target must be added to the target, mapped to a different value, or accepted as a loss. Records holding a value the target does not enable keep it, but users cannot reselect it, so decide deliberately.
- Compare required fields and page layouts. If two types differ in required fields, decide which rule survives, and flag any validation rule that must change.
- If a business process differs (for example different stage sets), map old `StageName` values to new ones explicitly.

### 4. Preserve the old distinction

If reports or automation need to tell the old groups apart after the merge, add a field (a picklist such as a sub-type) and populate it from the old record type before changing the type. Do this first, otherwise the information is lost.

### 5. Prepare automation and reports

Update flows, Apex, validation rules and report filters so they work with both the old and the new type while the migration runs, then remove the old references afterward. Deploy these changes before moving data. Update test classes so they do not create records with a type you are about to retire.

### 6. Move the data safely

- Export the affected records, with ID, current record type, and every field the type controls, as a backup. Keep it until sign-off.
- Rehearse in a Partial Copy or Developer Pro sandbox with realistic data.
- Update records in batches through an Apex batch or a data load tool, using a batch size you have tested. Salesforce limits DML to 10,000 rows per transaction, so keep batches well inside that, and lower them if triggers or flows are heavy.
- Consider bypassing non-essential automation for the load with a custom permission, and decide whether emails or outbound messages should be suppressed.
- Check the results: counts per record type before and after, error rows, and a sample comparison of key fields.

### 7. Switch defaults and access

Assign the target types in profiles and Permission Sets, set new defaults, and update the page layout assignments. Then remove the old types from those assignments. Tell users and integration owners what changed, and update any import templates.

### 8. Deactivate first, delete later

Make the old types inactive rather than deleting them. Watch for errors over an agreed period: failed flows, integration rejections, user questions and empty report sections. Delete a type only when nothing references it and the owner confirms. Deleting a record type that still has records requires choosing a replacement type for them, so confirm the replacement before you start.

### 9. Define the rollback path

Write down how to undo each step: reactivate the old type, restore assignments, and re-run an update from the backup export that sets the original `RecordTypeId`. Rollback is only reliable if the sub-type field or the backup file lets you identify which records came from which type.

## Output format

```
Object: [object]   Sandbox tested: [yes/no]

Inventory:
| Record type | Developer name | Active | Record count | Last created | Layout |

Dependencies found:
| Type | Where referenced | Item name | Action needed |

Mapping:
| Old type | Target type | Picklist gaps | Field or stage mapping | Decision |

Data migration:
- Backup: [what and where]
- Batch method and size: [..]
- Automation bypass: [..]
- Validation: [counts and checks]

Access and layout changes: [profiles, Permission Sets, layouts]
Deactivation date: [..]   Deletion criteria: [..]
Rollback: [steps]
Open risks and assumptions: [..]
```

## Quality checklist

- Every record type has a usage count and a most recent created date.
- Each reference area in step 2 was checked, and the result is recorded even when empty.
- Picklist, required field and stage differences are mapped, with decisions.
- Any distinction that reports still need is preserved in a new field before the change.
- A backup export exists and the migration was rehearsed in a sandbox.
- Batch size and automation behavior during the load are stated.
- Old types are deactivated before any deletion.
- The rollback steps are specific and can be carried out from the backup.

## Common mistakes

- **Trusting the record count alone.** A type with few records may drive an important integration or approval.
- **Missing Apex and formula text references.** Dependency tools do not catch everything, so search the metadata text.
- **Ignoring picklist gaps.** Records keep values that users can no longer select, which causes confusing edits.
- **Merging before preserving the distinction.** Once records share a type, you cannot recover the old grouping without a backup.
- **Deleting too early.** Inactive is reversible and deletion is not.
- **Forgetting test classes and data loads.** They fail on deployment or import when they name a retired type.
- **Loading with full automation on.** Emails, flows and triggers fire for every updated record.

## Example prompts

- "Plan the consolidation of our Case record types into three, and list everything that references them."
- "Which Opportunity record types are safe to retire? Show usage counts and dependencies."
- "Build the old-to-new mapping table for Account record types, including picklist gaps."
- "Write the data migration and rollback plan for moving Lead records to a single record type."
- "Check whether any flows, validation rules or reports break if we deactivate the Partner record type."
