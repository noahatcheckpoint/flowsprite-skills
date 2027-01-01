---
name: report-type-and-dashboard-requirements-intake
description: "Use when a vague report or dashboard request arrives and you need to turn it into a written specification (decision, metrics, report type, filters, owner) and check a draft against known records before release."
license: MIT
metadata:
  title: "Report and Dashboard Requirements Intake"
  category: "revops-reporting"
  author: "flowsprite"
  summary: "Turn a vague reporting request into a clear spec: the decision it supports, source objects, filters, report type, grouping and a named owner before building."
  tags: "reports, dashboards, requirements, report types, stakeholders"
  version: "1.0"
  updated: "2027-01-01"
---
# Report and Dashboard Requirements Intake

## When to use

Use this skill when someone asks for "a dashboard for pipeline", "a report on cases", or "something that shows how the team is doing", and you do not yet know what they will do with it. It also fits when an existing dashboard is distrusted, when a team report and a leadership dashboard give different numbers for the same question, or when a report has been rebuilt several times because the first version missed the point.

It covers the intake and specification of reports and dashboards, plus the draft check before release. It does not cover data cleanup, SOQL tuning, or building custom report types in depth; those can follow once the spec says a new report type is needed.

## What you need

- The requester, and the person who will act on the numbers if they are different people.
- Access to Setup to view report types, objects, fields and folders, and a sandbox or a personal folder for drafts.
- A short list of the objects involved and how they relate (for example accounts, opportunities, cases, or a custom object).
- Knowledge of which fields are reliably filled in and which are often blank.
- A handful of real records the requester can vouch for, whose values they already know. These are your check set.
- The sharing model in outline: who can see which records, and which folders the audience can open.
- A named person willing to own the report after release.

## Process

1. **Ask what decision the report supports.** Start with: "What will you do differently depending on what this shows?" Write the answer in one sentence. If there is no decision, the request is curiosity, and a list view may be enough. Capture who will look at it and how often.

2. **Define each metric in plain words.** For every number, write a sentence a new colleague could apply without asking. "Pipeline" might mean open opportunities closing this quarter, excluding some stages. "Resolved" might mean a case with a closed status, not a case with a reply. Note which field and which date field decide membership, for example CloseDate or CreatedDate.

3. **Choose the primary object.** The primary object is the thing you count or sum. If the request is "accounts with no open opportunities", the primary object is account, and the report type must allow accounts without children. If it is "opportunities by account industry", the primary object is opportunity.

4. **Pick the report type.** Review the standard report types for the primary object. Note whether each one is "with" or "with or without" the related object, because that choice decides whether records with no related rows appear. Use a custom report type only when no standard type reaches the needed fields or relationships. Consider a joined report or a cross filter when one type cannot express the question.

5. **Set filters and date logic.** Write each filter as a sentence: field, operator, value, and reason. Use relative dates (such as LAST_QUARTER, THIS_QUARTER, THIS_FISCAL_QUARTER, LAST_N_DAYS) rather than fixed dates, so the report stays current. State which date field the range applies to. Decide how to treat blanks and test or internal records. Confirm the scope setting (my, team or all records) matches who should be counted.

6. **Decide grouping, columns and summaries.** Choose the rows and groupings that answer the decision, and keep columns to what the reader needs. Use summary fields for totals and a sensible grouping order. Pick the chart type last, and match it to the question: comparison, trend or share.

7. **Plan the dashboard layout if one is requested.** Map each component to one report and one question. Put the headline number first. Set the running user deliberately: a fixed running user shows everyone the same data, while a viewing-user setting shows each person what their own access allows. Decide which fits the audience and the sharing model, and record the choice.

8. **Build a draft.** Create it in a personal folder, not the shared one. Name it by its purpose, not by the requester.

9. **Check against known records.** Take the check set and confirm each record appears or is excluded for the reason you expect. Reconcile at least one total by hand, against a list view, or against a second report built differently. Investigate every mismatch; it usually points to a filter, a report type join, a blank field, or a sharing limit.

10. **Review with the requester.** Show the draft and the written definitions together. Ask them to confirm that the numbers match their expectation for the check records, and record changes.

11. **Confirm folder access and owner.** Place the report in a folder whose audience matches the intended readers, with view-only access for most people. Confirm that readers can see the underlying fields and records. Name the owner and a backup, and note when the definition should be reviewed.

12. **Release and follow up.** Move it to the shared folder, tell the audience what it measures and what it does not, and check after a reporting cycle that it is being opened and that nobody has built a rival version.

## Output format

Deliver a one-page report specification containing:

1. **Purpose**: the decision, the audience, the cadence.
2. **Metric definitions**: one plain-language line per metric, with the field and date field used.
3. **Data source**: primary object, report type, and why it was chosen, including the with or without related-record setting.
4. **Filters and date logic**: a list of sentences, each with its reason.
5. **Layout**: groupings, columns, summaries, chart type, and for dashboards the component list and running user choice.
6. **Validation log**: each check record, expected result, actual result, and pass or fail.
7. **Governance**: folder, access level, owner, backup, review date.

## Quality checklist

- The decision the report supports is written in one sentence.
- Every metric has a plain-words definition and a named source field.
- The primary object and report type are stated, with the reason for the join behavior.
- Filters list field, operator, value and reason, and date ranges use relative values where suitable.
- Blank values and internal or test records have an explicit treatment.
- The draft was checked against known records, and at least one total was reconciled a second way.
- Dashboard components each answer one question, and the running user setting was chosen on purpose.
- Folder access matches the audience, and readers can see the records behind the numbers.
- A named owner and backup exist, and the requester signed off on the definitions.

## Common mistakes

- **Building before asking.** A report created from a one-line request usually needs rebuilding. Get the decision first.
- **Undefined metrics.** Colleagues read "won" or "active" differently, and the dashboard loses trust. Write definitions down.
- **Wrong report type.** A type that requires a related record silently drops parents without one. Check the with or without setting.
- **Fixed dates.** A hard-coded range goes stale. Use relative date filters.
- **Ignoring blanks.** Records with an empty field fall out of filters and groupings. Decide where they belong.
- **Skipping the record check.** A report that looks plausible can still be wrong. Test against records whose values you know.
- **Mismatched running user.** A fixed running user can expose data to people who would not otherwise see it, and a viewing-user setting can show different totals to different readers. Choose deliberately.
- **Crowded dashboards.** Components with no clear question add noise. Remove them.
- **No owner.** A report with nobody responsible drifts. Name an owner before release.
- **Publishing straight to the shared folder.** Drafts confuse readers. Release only after sign-off.

## Example prompts

- "A sales VP asked for a pipeline dashboard. Give me the intake questions I should ask and a spec template to fill in."
- "Help me choose between standard report types for listing accounts that have no open opportunities, and explain the join behavior."
- "Review this report definition and point out where the metric, date field or filters are ambiguous."
- "Design a validation plan for a new case backlog report using a small set of known records."
- "Our leadership dashboard disagrees with a team report. Walk me through finding the difference in definitions, filters and report types."
