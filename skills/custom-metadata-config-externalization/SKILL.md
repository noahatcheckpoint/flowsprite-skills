---
name: custom-metadata-config-externalization
description: "Use when Apex, flows or formulas contain hard-coded record IDs, thresholds, names or picklist mappings that break between sandboxes and production. It finds each literal and moves it into custom metadata, custom settings or custom labels that deploy with the code."
license: MIT
metadata:
  title: "Move Hard-Coded Values into Custom Metadata"
  category: "devops-release"
  author: "flowsprite"
  summary: "Find hard-coded IDs, thresholds and mappings in Apex and flows, then move them to custom metadata or custom settings so they deploy cleanly between orgs."
  tags: "custom metadata, configuration, hard-coded values, deployment"
  version: "1.0"
  updated: "2026-12-27"
---
# Move Hard-Coded Values into Custom Metadata

## When to use

- A deployment worked in a sandbox and failed or misbehaved in production because a literal record ID pointed at nothing.
- Apex or a flow contains a threshold, a queue name, a record type name or a picklist mapping that admins keep asking developers to change.
- A code review turned up 15 or 18 character IDs, repeated string literals or large if-else chains that translate one value into another.
- You are preparing a new sandbox refresh or a multi-org rollout and want the automation to stop depending on org-specific data.

For building brand new configuration objects with no existing code to clean up, or for data migration of business records, use a different skill. This one finds literals and relocates them.

## What you need

Ask for these first. If something is missing, proceed and list the gap in the output.

1. **The code and automation:** Apex classes and triggers, flow definitions, formula fields, validation rules and any other metadata where literals might live. Prefer file contents over a list of names.
2. **The environments:** which sandboxes and production the metadata moves between, and which of them hold different record data.
3. **Who changes values:** whether admins, developers or release managers will edit the values, and whether the values must differ per org.
4. **Deployment method:** change sets, a metadata source repository, or packages. This decides how configuration records travel.
5. **Test conventions:** how existing tests create data and whether any use SeeAllData.

## Process

### 1. Inventory the literals

Search every place logic can hide a value:

- Apex: strings that look like IDs, hard-coded names passed to SOQL filters, numeric thresholds, repeated string constants, and maps built in code.
- Flows: Get Records filters using a literal ID or name, decision conditions with fixed numbers, assignments of fixed owners or queues, and formulas inside flows.
- Formulas, validation rules and formula fields: record IDs, profile names, role names and magic numbers.
- Email templates, report filters and other metadata where an ID may be pasted in.

Record each finding with its location, the literal, what it means in business terms, and whether the value differs between orgs.

### 2. Classify each value

Decide per value, not per project:

| Kind of value | Usual fit |
|---|---|
| A mapping or rule set with several fields per row, needed in every org and deployed with code | Custom metadata type |
| A value that must differ per org or per user and is edited after deployment, such as a switch or an endpoint | Hierarchy or list custom setting, with data loaded separately in each org |
| User-facing text that may need translation | Custom label |
| A true constant that never varies and is not business policy | Leave it as an Apex constant |
| A record ID | Replace it with a lookup by a stable key such as DeveloperName or a unique name, not with another stored ID |

Platform facts that drive the choice: custom metadata records are metadata, so they deploy with the type and can be included in packages. Custom setting records are data, so they do not travel with a deployment and must be loaded in each org. Custom metadata can be read in Apex and in flows. Record IDs differ between orgs for almost all data, so never store an ID as the configured value when a name or developer name can identify the record.

### 3. Design the type

For each custom metadata type or setting:

- Name it for the business concept, not the code that uses it.
- Create one field per attribute, using the narrowest field type that fits (checkbox, number, text, picklist).
- Use the record label and DeveloperName as the stable key that code looks up.
- Add an Active checkbox if admins need to switch a row off without deleting it.
- Decide visibility: protect the type if it holds values that should not be seen by subscribers of a package, and set who can edit the records through Permission Sets.

### 4. Create and load the records

Create the type, then create the records in a sandbox. Keep records in source control alongside the code so the same values deploy everywhere. For values that differ per org, create the record with the safe default and document who sets the real value after deployment. For custom settings, write a post-deploy step or a short Apex script that loads the data in each org.

### 5. Replace the literals

- In Apex, read the configuration through a small accessor class. Cache the result in a static variable for the transaction so a loop does not repeat the lookup. Fail with a clear error message that names the missing record when configuration is absent; do not silently use a default.
- In flows, use Get Records on the custom metadata type, filter by DeveloperName, and reference the returned fields in decisions and assignments. Handle the case where nothing is returned.
- In formulas, use custom labels or custom metadata references where the platform allows them; otherwise move the logic to a field populated by automation.
- Replace record ID lookups with a query by developer name or another stable key, for example a queue found by its DeveloperName.

Make one change per value so each can be reviewed and reverted separately.

### 6. Write tests

Custom metadata records cannot be created in a test with DML, so design for that:

- Let tests read the real deployed records, and assert behavior for each configured row, not only the first one.
- For paths that need different values, make the accessor class return a value that tests can override through a test-visible setter or an injectable interface.
- Cover the missing-configuration path and an inactive row.
- Create all other data in tests; do not rely on SeeAllData.
- Cover a boundary on each threshold: one value below, at, and one above.

Meet the platform minimum of 75% coverage on deployed Apex, and judge the tests by whether each configured value changes an assertion.

### 7. Deploy the records with the code

Include the type, its fields, the records, the accessor class, the changed flows and the Permission Sets in the same deployment or an ordered sequence: type and fields first, then records, then code and flows that read them. Validate against the real target before the real deploy. After deployment, confirm values in each org, load custom setting data, and activate flows if your org settings require it.

### 8. Document ownership

Write down for each configuration type: who may edit it, what each field means, which code reads it, and how a change reaches production. Admins editing a custom metadata record in production create drift from source control, so decide whether edits are made in source and deployed, or made in the org and retrieved back.

## Output format

```
Scope: [orgs, code areas reviewed]

Literal inventory
- [location]: [literal] -> [business meaning], differs per org: yes/no

Decisions
- [value]: custom metadata / custom setting / custom label / keep constant, [reason]

New configuration
- [type name]: [fields], [records to create], [who edits]

Code changes
- [component]: [what was replaced and how it is read]

Tests
- [test class]: [values and boundaries covered]

Deployment plan
- [ordered steps, post-deploy data loads]

Open questions: [missing inputs]
```

## Quality checklist

- Every literal found is listed with its meaning, and each has a decision, even if the decision is to keep it.
- No stored record ID remains where a developer name or unique key could identify the record.
- Values that must differ per org are in a mechanism whose data loads per org, and the load step is written down.
- Code fails loudly with a named error when configuration is missing.
- Configuration is read once per transaction, not inside loops.
- Tests cover each configured row, threshold boundaries, the inactive case and the missing case.
- The type, fields, records and consuming code deploy in a valid order and were validated against the target.
- Ownership and the edit path for each configuration type are documented.

## Common mistakes

- **Moving an ID into configuration.** The ID is still wrong in the next org. Store a name or developer name and look the record up.
- **Choosing a custom setting for values that should deploy.** Setting data does not travel with the deployment, so production comes up empty.
- **Querying configuration inside a loop.** Load once and keep it in a static map.
- **Silent defaults.** Falling back to a guessed value hides a missing record until the wrong thing happens in production. Throw a named error instead.
- **Tests that only check the first row.** A mapping with many rows needs assertions that prove each one is applied.
- **Editing production records by hand.** The next deployment overwrites or conflicts with them. Agree on one source of truth.
- **Over-externalizing.** Turning every constant into a record adds maintenance. Keep constants that are not business policy.
- **Forgetting flows and formulas.** A search limited to Apex leaves the same literals in automation.

## Example prompts

- "Scan these Apex classes and flows for hard-coded IDs and thresholds, and tell me which should be custom metadata."
- "Our lead routing trigger uses three queue IDs. Replace them so the code works in every sandbox."
- "Should this discount threshold be a custom setting or custom metadata? It differs between our sandbox and production."
- "Write the accessor class and tests for a custom metadata type that maps country to sales region."
- "Give me a deployment order for the new custom metadata type, its records and the flow that reads them."
