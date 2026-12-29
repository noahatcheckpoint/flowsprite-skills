---
name: email-template-and-deliverability-setup
description: "Use when automated Salesforce emails land in spam, show the wrong sender, stop after a sandbox refresh, or break after a merge field change. Covers org-wide addresses, templates, deliverability access levels, and tested sends."
license: MIT
metadata:
  title: "Email Template and Deliverability Setup"
  category: "admin-config"
  author: "flowsprite"
  summary: "Set up org-wide email addresses, templates and deliverability settings, then test sends from a sandbox before users rely on them."
  tags: "email, templates, deliverability, org-wide address"
  version: "1.0"
  updated: "2026-12-29"
---
# Email Template and Deliverability Setup

## When to use

- Automated emails from Flow, Apex, approval processes or email alerts reach spam folders or are not delivered at all.
- Messages show the running user's name or address as the sender instead of a shared business address.
- A template stopped rendering correctly after a field was renamed, deleted or had its type changed.
- A sandbox was refreshed and no email arrives, or emails reach real customers by mistake.
- Nobody can say who owns a given template or sender address, or which automation uses it.
- A new sending address or a batch of new templates is about to go live and needs a tested rollout.

## What you need

Collect the items below before you draft anything. If an item is unavailable, continue with the plan and write down the assumption you made in its place.

1. **Email sources:** every Flow, Apex class, approval process, workflow email alert and manual send that produces email.
2. **Current senders:** the From addresses in use today, including individual user addresses and any org-wide addresses already defined.
3. **Template list:** Lightning templates, classic templates and any others in use, with folder, owner and last modified date.
4. **Sending domain facts:** which domains the business sends from, and who manages DNS for them, so authentication records can be reviewed.
5. **Sandbox list:** each sandbox and its current email deliverability access level.
6. **Test inboxes:** a few real mailboxes on different providers, such as Gmail and Outlook, plus an internal one.
7. **Owners:** a named person or team for each sender and template.

## Process

### 1. Inventory every sender and template

Build a table with one row per email-producing automation. Columns: automation name, type, template used, From address, recipient type (customer, internal, partner), and owner. Use Flow Trigger Explorer and the list of email alerts to find automation, and search Apex for the classes that send mail. Mark anything you cannot trace as unknown, and resolve it before go-live.

### 2. Map each sender to an org-wide address

Decide which business addresses should be used for sending, for example a support address and a notifications address. For each one:

- Create an org-wide email address in Setup and complete the verification step. The address cannot be used until the confirmation link in the message sent to it is opened.
- Set the allowed profiles for the address so that only the profiles that need it can select it.
- Point email alerts, Flow send actions and Apex mail code at the org-wide address instead of the running user.
- Leave the default From behavior for user-driven emails alone unless there is a stated reason to change it.

Keep one address per purpose. A single shared address that serves many unrelated purposes is hard to monitor and hard to reply to.

### 3. Review deliverability authentication

Work with the person who manages DNS for the sending domain. Confirm that the domain has the sender authentication records the business relies on, and that the Salesforce sending setup follows the organization's policy for signing outbound messages. Record who made each change and when. Do not edit DNS without the owner's approval.

### 4. Check the access level for email deliverability

In Setup, open the deliverability settings and read the access level in each org:

- **No access:** no email leaves the org.
- **System email only:** only system-generated messages such as password resets are sent.
- **All email:** all outbound email is sent. This is the normal setting for production.

Salesforce sets a sandbox to system email only after a refresh. Raise the level only when you intend to test, and lower it again afterward so test data never reaches real people. Record the level you found and the level you set, per org.

### 5. Prepare sandbox data safely

Before any send test, check that contact, lead and user email addresses in the sandbox are safe. If production data was copied, the addresses may be real. Mask or replace them with test addresses before raising the access level to all email. Keep the test inboxes as the only recipients.

### 6. Document merge field dependencies

For each template, list every merge field it uses, including related-record fields and custom fields. Record the object name, the field API name, and whether the field is required to render a sensible message. Then:

- Note which fields can be blank and what the template shows when they are. Add fallback text or a conditional block where a blank would look broken.
- Use the dependency tracking available for custom fields to find templates that reference a field before it is changed or deleted.
- Check that the sender and the recipient context can read the referenced fields. A merge field renders blank when the sending context lacks access to it.

### 7. Send test messages

For each template, send a test from the sandbox to the sample inboxes. Use a record that has all fields filled and a record that has the optional fields blank. For each message check:

- The From name and address match the org-wide address.
- The Reply-To address is correct and monitored.
- The subject and body render with no raw merge syntax visible.
- Links, images and the footer or unsubscribe wording are correct.
- The message arrives in the inbox, not the spam folder, on each test provider.
- Bulk sends stay inside the daily email limits for the org; check the current limits in Salesforce documentation before a large test.

If a message is filtered, read the message headers in the receiving mailbox before changing anything, and pass the findings to the DNS owner.

### 8. Handle bounces and failures

Confirm who watches bounce notices and failed sends. Check the bounce management settings and decide whether bounced addresses should be flagged on the record. For Apex sends, make sure the code inspects the send result and does not ignore failures.

### 9. Promote and record

Move the templates and settings through the normal deployment path. After deployment, confirm the production org has the correct access level, that the org-wide addresses are verified in production, and that one controlled live send arrives as expected. Finish the register with owner, review date and a note on what to retest when a field changes.

## Output format

```
Email setup register   Owner: [name]   Review date: [date]

Senders:
| Org-wide address | Purpose | Allowed profiles | Verified | Owner |

Automations:
| Automation | Type | Template | From address | Recipient type |

Templates:
| Template | Folder | Merge fields (object name, field API name) | Blank handling | Owner |

Deliverability by org:
| Org | Access level found | Access level set | Date | By |

Test results:
| Template | Record used | Inbox provider | Landed in inbox? | Rendering issues |

Open items and assumptions: [list]
```

## Quality checklist

- Every automation that sends email appears in the inventory with a named owner.
- Each customer-facing sender is a verified org-wide address, not a personal user address.
- Allowed profiles are set on each org-wide address.
- The deliverability access level is recorded for every sandbox and for production.
- Sandbox contact addresses were checked or masked before any send test.
- Each template lists its merge fields and what happens when each is blank.
- Test messages were sent to several inbox providers and checked for spam placement.
- Someone is named to watch bounces and failed sends.
- The register has a review date.

## Common mistakes

- **Sending from the running user.** Messages then change sender whenever a different user triggers the automation, and replies go to the wrong person. Use an org-wide address.
- **Skipping verification.** An unverified org-wide address cannot be used, and the failure is easy to miss until go-live.
- **Raising sandbox access to all email on copied data.** Real customers can receive test messages. Mask the addresses first.
- **Testing only with a complete record.** Blank fields expose broken greetings and empty sections. Always test a sparse record too.
- **Deleting or renaming a field without checking templates.** Merge fields break silently. Check dependencies first.
- **Treating spam placement as a Salesforce setting only.** Domain authentication belongs to the DNS owner, so involve them early.
- **No owner.** Without a named owner, no one retests after a change, and problems return.

## Example prompts

- "Inventory every email alert, Flow send and Apex email in our org and map each to an org-wide address."
- "Our sandbox stopped sending after the refresh. What should I check and in what order?"
- "Build a test plan for the templates we are moving to production, including blank-field cases."
- "List the merge fields each of these templates depends on and flag the ones that could render blank."
- "Our support emails land in spam at one provider. Walk me through what to collect before I talk to the DNS owner."
