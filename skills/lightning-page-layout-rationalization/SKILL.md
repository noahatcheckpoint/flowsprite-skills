---
name: lightning-page-layout-rationalization
description: "Use when a Lightning record page is crowded and you need to simplify it per role with Dynamic Forms, tabs and visibility rules, then activate it with a tested plan that can be reverted."
license: MIT
metadata:
  title: "Lightning Record Page Rationalization"
  category: "admin-config"
  author: "flowsprite"
  summary: "Simplify a crowded Lightning record page using visibility rules, tabs and component review so each role sees only what it needs."
  tags: "Lightning pages, Dynamic Forms, page layout, user experience"
  version: "1.0"
  updated: "2026-12-21"
---
# Lightning Record Page Rationalization

## When to use

- A Lightning record page has grown crowded with fields, related lists and components that most users never touch.
- Users ask where key data lives, or scroll a long way to reach the fields they use daily.
- Different roles (sales, service, operations) share one page, and each role sees items meant for another.
- A page still relies on a classic page layout for its fields and you want to move to Dynamic Forms.
- You are preparing a redesign and need documented visibility rules and a plan to activate and revert the change.

## What you need

Gather these before starting. When something is missing, proceed and write down the assumption you made.

1. **Object and page:** which object, and which Lightning record pages are in scope.
2. **Roles and apps:** the profiles, Permission Sets and apps that use the page today.
3. **Access:** the ability to open Lightning App Builder in a sandbox and in production, and to view page layouts, validation rules and Permission Sets.
4. **Stakeholders:** a few real users from each role who can say what they use, plus an approver.
5. **Constraints:** required fields, compliance-sensitive fields, and any mobile use of the page.
6. **Change window:** when the new page can be activated and who tests it.

## Process

### 1. Inventory the current page

List every component on the page: the record detail, highlights panel, related lists, report charts, custom components, flows, and any tabs or accordions. For each field in the detail area, note its API name, label, whether it is required (on the field definition or only by the page layout), and whether it is editable. Record which page is assigned to which app, record type and profile combination.

With Dynamic Forms, the Lightning page becomes the source of field placement for that page instead of the page layout. A requirement set on the field definition still applies. A requirement that exists only on the layout does not carry over, so check this before you migrate.

### 2. Ask each role what it uses

Walk through the inventory with each role. For every item, mark it as used daily, used sometimes, or never. Ask what users look for first when they open a record. Where possible, watch a user work a record instead of relying on memory. Keep the answers in a table by role.

### 3. Classify items

Sort each field and component into one of these groups:

- **Always visible:** key data every role needs, placed near the top.
- **Role specific:** shown only to some roles, using visibility rules.
- **Situational:** relevant only when a field value or record type says so, such as a stage or status.
- **Rarely used:** moved to a secondary tab or a collapsed section.
- **Remove:** items nobody uses that hold no required data. Removing a field from a page does not delete the field or its data.

Do not use a hidden field as a security control. Visibility rules change only what the page shows; FLS and sharing decide who can access data. If a field must be protected, change FLS.

### 4. Design the page

Sketch the structure before building. A common pattern is a highlights area, a main tab with the key fields in a few sections, a second tab for related lists, and a tab for details that few people need. Keep the number of tabs small and name each by purpose.

Design the visibility rules:

- Use filters on fields, sections and components. Conditions can test record fields, the running user's permissions, device form factor, and other supported criteria.
- For role-based rules, prefer a custom permission assigned through Permission Sets, since it survives profile changes. Use profile conditions only when the setup is simple.
- Keep each rule easy to read. Avoid long chains of nested conditions, and record the intent of each rule in plain words.
- Confirm that no rule hides a field required for saving, since users would then be unable to save the record.

### 5. Build in a sandbox

Clone the existing page and leave the active one untouched. Convert the field section to Dynamic Forms where the object supports it, add the tabs, and apply the visibility rules. Name the new page clearly so it cannot be confused with the old one. Use the preview option to check the page for different record types and devices.

### 6. Test with real personas

Log in as, or use a test user holding, each role's access. For each persona test:

- The key fields are visible near the top and editable where expected.
- Hidden items stay hidden and appear when their condition is met.
- Creating, editing and saving a record works, including required fields and validation rules.
- Related lists and actions the role needs are still present.
- The page works in the mobile app if mobile users exist.
- Page load is acceptable. Many components with heavy queries slow a record page, so remove extras.

### 7. Plan the activation

Decide the assignment scope: org default, app default, or an app, record type and profile combination. Assigning by app and profile lets you roll out to one team first. Write down the old assignments exactly so they can be restored.

Move the page to production by deploying metadata or by rebuilding it, then check the assignments in production, since they do not always match the sandbox. Activate for a pilot group first, gather feedback for an agreed period, then widen the scope.

### 8. Document and hand over

Record each visibility rule, its reason and its owner. Tell users what moved and where. Update training notes and screenshots in help material. Agree who reviews the page on a regular schedule, since pages grow cluttered again without an owner.

### 9. Keep the rollback ready

Leave the old page in place and unassigned instead of deleting it. To revert, reassign the old page to the same app, record type and profile combinations. Delete the old page only after the pilot and the full rollout are signed off.

## Output format

```
Object and page: [..]   Sandbox tested: [yes/no]

Inventory:
| Item | Type (field/component) | Required | Used by role A | Role B | Role C | Decision |

Visibility rules:
| Item | Rule | Reason | Owner |

Page structure:
- Highlights: [..]
- Tab 1: [name, sections]
- Tab 2: [name, sections]

Assignment plan:
| App | Record type | Profile or permission | Old page | New page |

Test results: [persona, result]
Pilot group and dates: [..]
Rollback steps: [..]
Open risks and assumptions: [..]
```

## Quality checklist

- Every field and component on the old page is in the inventory with a decision.
- Each role has confirmed what it uses.
- No field is hidden as a substitute for FLS or sharing.
- Required fields remain visible whenever a user could need to save.
- Each visibility rule has a plain-language reason and an owner.
- The page was tested per persona, per record type and on mobile if relevant.
- Old assignments are written down and the old page is still available.
- A pilot group is named before the full rollout.

## Common mistakes

- **Deciding without the users.** An admin's guess about unused fields often removes something a team needs weekly.
- **Treating visibility as security.** Hidden fields can still appear in reports, list views and the API. Change FLS to protect data.
- **Hiding a required field.** Users then hit save errors they cannot fix on the page.
- **Overly complex rules.** Deeply nested conditions are hard to debug and break when picklist values change.
- **Piling on tabs.** Too many tabs move the clutter instead of removing it.
- **Editing the active page directly.** There is no clean way back, so clone it first.
- **Assuming sandbox assignments match production.** Check app, record type and profile assignments after deployment.
- **Deleting the old page too early.** Keep it until the rollout is signed off.

## Example prompts

- "Help me inventory the Opportunity record page and plan which fields move to a secondary tab."
- "Design Dynamic Forms visibility rules so service agents and managers see different sections on Case."
- "Write the activation and rollback plan for a new Account page assigned by app and profile."
- "Review this list of fields and components and tell me which ones to ask each role about before removing them."
- "Draft the test script for the new Lead page covering each persona and the mobile app."
