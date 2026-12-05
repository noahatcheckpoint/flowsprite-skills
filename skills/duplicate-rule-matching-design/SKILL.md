---
name: duplicate-rule-matching-design
description: "Use when designing or tuning matching and duplicate rules for leads, contacts and accounts, setting separate actions for UI and API saves, and testing them on realistic sample data before activation."
license: MIT
metadata:
  title: "Duplicate and Matching Rule Design"
  category: "data"
  author: "flowsprite"
  summary: "Design matching and duplicate rules for leads, contacts and accounts, then test them against realistic sample data before activation."
  tags: "duplicate rules, matching rules, data quality, leads, accounts"
  version: "1.0"
  updated: "2026-11-28"
---
# Duplicate and Matching Rule Design

## When to use

- Users ignore duplicate alerts because the rule fires on records that are clearly different.
- Users or integrations are blocked from saving legitimate records because the rule is too strict or too broad.
- Duplicate leads, contacts or accounts keep appearing from web forms, imports or integrations.
- You are about to activate a new duplicate rule or change an existing matching rule.
- You need a defined action for create, edit and API paths, not one setting for everything.

For merging or cleaning up duplicates that already exist, use a data cleanup skill. This skill is about preventing and detecting them going forward.

## What you need

Ask for these before designing. If something is unknown, state the assumption you made and mark it to confirm.

1. **Objects in scope:** leads, contacts, accounts, or a mix. Also whether person accounts are enabled.
2. **How records arrive:** manual entry in the UI, web-to-lead, imports, integrations, or sync tools. Each path may need different behavior.
3. **What counts as a duplicate to the business:** same person, same company, same site or location. Get a plain-language definition per object.
4. **Fields that are reliably populated:** email, phone, company, name, website, billing address. Ask which are often blank.
5. **A sample of real or realistic records:** include known duplicates and known near-misses that are not duplicates.
6. **Who owns resolving duplicates**, and whether they will actually review reports.
7. **A sandbox** where the rules can be tested without touching production data.

## Process

### 1. Define the duplicate per object

Write one sentence per object. Examples of the shape: a lead is a duplicate when the same person is already a lead or contact; an account is a duplicate when it is the same legal company at the same location. Decide whether cross-object matching is needed, such as a new lead against existing contacts. A duplicate rule on one object can compare against another object, but only if a matching rule exists for that pairing.

### 2. Choose match fields

Pick the smallest set of fields that identifies the entity.

- **Leads and contacts:** email is the strongest key, then first and last name, then company or account, then phone.
- **Accounts:** account name plus a location signal such as billing city, Billing Country or website. Name alone is too loose for common names.
- Avoid fields that are often blank unless you also decide what a blank means. Check how blanks behave in the matching rule rather than assuming. A rule can be set to treat blank fields as a match or not, and the choice changes results a lot.

### 3. Decide exact or fuzzy per field

- **Exact:** use for email, external IDs and other identifiers where near matches are not meaningful.
- **Fuzzy:** use for names, company names and street addresses, where typos, nicknames and abbreviations are common. Standard matching rules use fuzzy methods for name fields and account names.
- Combine conditions with AND and OR deliberately. A rule that matches on last name OR company will flag far too much. A rule that needs every field to match will miss typos.
- Use standard matching rules as a starting point. Standard rules cannot be edited, so create a custom rule when you need different fields.

### 4. Build the matching rule

In Setup, create a matching rule for the object, add the field conditions and set the matching method per field. Save it, then activate it and check its status. A matching rule must be active before a duplicate rule can use it, and activation can take a while on a large org because the match index must be built. Do not test until it shows as active.

### 5. Build the duplicate rule with separate behavior per path

For each duplicate rule, set the action separately for create and edit, and separately for users working in the UI and for API or other non-UI saves. Each action can be Allow or Block, and Allow can be combined with an alert and with a report entry.

| Path | Typical starting action | Reason |
|---|---|---|
| UI create | Allow with alert | Users see the match and decide |
| UI edit | Allow, alert optional | Blocking edits traps users on old data |
| API and integration create | Allow and report, or block for exact identifier matches | Integrations cannot respond to an alert |
| Import | Allow and report, then review | Loads need to finish; review after |

Use Block only where a match is almost certainly wrong, such as an exact email match on a lead. Use alert where judgment is needed. Use report to log matches without interrupting anyone. Also add record-level conditions if some records, such as a certain record type, should be skipped.

Tell each integration owner what to expect. A save that is blocked returns an error to the caller. A save that would only alert can also return an error unless the request sends the option that allows saving duplicates. Agree on the behavior before launch.

### 6. Test before activation

Build a test set and run it against the rule in a sandbox, using clearly labeled test records.

- **Typos:** transposed letters in names, missing letters in the company name.
- **Nicknames:** short and long first names for the same person.
- **Blank fields:** a record with no email, one with no company, one with only a last name.
- **Formatting:** phone numbers with and without punctuation, company suffix variants, extra spaces and capitalization.
- **Near-misses that must not match:** colleagues at one company, two branches of a chain, family members sharing a phone.

Record, for each test, whether the rule matched and whether it should have. Fix the rule, not the test data, when they disagree. Test each path separately: UI create, UI edit, a data load and an API insert.

### 7. Activate in steps

Activate the duplicate rule, starting with report or alert. Tighten to Block only after reviewing real matches. Communicate the change to users and to integration owners before it goes live.

### 8. Review after launch

Use duplicate record sets and duplicate rule reports to see what the rules caught. Review a sample of flagged sets: if many are false positives, loosen the rule; if known duplicates are slipping through, add a match field or switch a field to fuzzy. Repeat after the first few weeks, then on a schedule the data owner agrees to.

## Output format

```
Object scope: [objects, cross-object pairs]
Duplicate definition: [one sentence per object]

Matching rule: [name]
- Fields and method: [field: exact or fuzzy, blanks handling]
- Logic: [AND / OR structure]

Duplicate rule: [name]
- Compares against: [object and matching rule]
- Actions: [UI create, UI edit, API create, API edit: alert, block or report]
- Conditions to skip: [record types or other filters]

Test results:
| Case | Expected | Actual | Fix |

Rollout: [order of activation, who is told]
Review plan: [report used, owner, cadence]
```

## Quality checklist

- Each object has a written definition of a duplicate.
- Match fields are populated often enough to be useful, and blanks are handled on purpose.
- Every field has an explicit exact or fuzzy choice.
- Create, edit, UI and API paths each have a stated action.
- Block is used only where a match is nearly certain.
- Tests cover typos, nicknames, blanks and near-misses that must not match.
- The matching rule was confirmed active before testing.
- Integration owners know how alerts and blocks surface in the API.
- A named person reviews duplicate record sets after launch.

## Common mistakes

- **One rule, one action for everything.** Blocking in the UI and the API alike breaks loads and frustrates users. Set paths separately.
- **Matching on name alone.** Common names flood users with false alerts, and they start clicking through.
- **Blocking too early.** Start with alert or report, read the real matches, then tighten.
- **Testing only the obvious pair.** Exact copies always match. The value is in typos, nicknames and blanks.
- **Forgetting integrations.** A sync tool that hits a block may fail silently or retry forever. Agree on behavior first.
- **Treating the rule as finished at launch.** Data changes. Review duplicate record sets on a schedule.
- **Trying to edit a standard rule.** Create a custom one instead.
- **Assuming existing duplicates are cleaned.** Rules act on saves, so records already in the org need a separate cleanup.

## Example prompts

- "Design matching and duplicate rules for leads so web form submissions do not create copies of existing contacts."
- "Our account duplicate rule fires on every company with a common name. Tighten it without missing real duplicates."
- "Give me a test set of lead records covering typos, nicknames and blank emails to try against a new matching rule."
- "Set the duplicate rule so users get an alert in the UI but our integration loads are reported, not blocked."
- "Review the duplicate record sets from the last month and tell me whether to loosen or tighten the contact rule."
