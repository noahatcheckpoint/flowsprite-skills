---
name: sandbox-refresh-readiness-checklist
description: "Use before and after a Salesforce sandbox refresh to capture org-specific settings, script the restore, and verify logins, integrations, scheduled work and test data so the sandbox is usable again without late surprises."
license: MIT
metadata:
  title: "Sandbox Refresh Readiness Plan"
  category: "devops-release"
  author: "flowsprite"
  summary: "Plan what to capture before and restore after a sandbox refresh so integrations, users and test data work again quickly."
  tags: "sandbox, refresh, post-refresh, integrations, test data"
  version: "1.0"
  updated: "2026-11-29"
---
# Sandbox Refresh Readiness Plan

## When to use

- A sandbox refresh is scheduled and you need a written list of what to capture first.
- A sandbox was just refreshed and integrations, jobs or test data are missing or misbehaving.
- You own several sandboxes and want one repeatable refresh routine instead of memory and chat threads.
- A release manager needs to know when a sandbox will be ready for testing again after a refresh.
- A post-copy script does not exist yet and the team keeps redoing the same manual steps.

For moving metadata between orgs, use a deploy review skill. This one covers the lifecycle around a refresh, not the deploy itself.

## What you need

Ask for these first. If something is missing, continue and list the gap in the output.

1. **The sandbox:** its name, type (for example Developer Pro or Partial Copy), and its source org.
2. **Who uses it:** developers, testers, integration partners, trainers, and any freeze window they need.
3. **Integrations:** every system that calls into the sandbox or is called from it, with the sandbox endpoint each one should use.
4. **Org-specific configuration:** named credentials, external credentials, custom settings, custom metadata, custom labels and remote site entries that differ from production.
5. **Automation that runs on a clock:** scheduled Apex, scheduled flows, batch jobs and report subscriptions.
6. **Test data needs:** which records, volumes and user setups testers depend on.
7. **Access to the org:** permission to view Setup, run Apex and export data.

## Process

**1. Inventory what is org-specific.** Walk Setup and the code base looking for anything whose value differs between production and the sandbox. Check named credentials and their principals, external credentials, custom settings and custom metadata with endpoint or flag values, remote site settings, outbound message endpoints, email deliverability, scheduled jobs, connected app and OAuth settings, single sign-on settings, and any hard-coded environment names in Apex or flows. Search Apex for URL strings and for custom setting reads so you find values nobody remembered.

**2. Decide where each item will come from after refresh.** Sort the inventory into three groups:

- Comes back by itself because it is copied from the source org and is correct there.
- Copied but wrong for a sandbox, such as a production endpoint. These must be overwritten.
- Not present or not usable after refresh, such as secrets, test users, scheduled jobs and loaded test data. These must be recreated.

If you are unsure which group an item belongs to, mark it as unknown and check it during the first refresh instead of assuming.

**3. Capture before the refresh.** Refreshing replaces the sandbox, so anything that exists only there is lost. Before you start:

- Export the values of org-specific custom settings and custom metadata records that were set by hand in the sandbox.
- Record the list of scheduled jobs with their names, schedules and running users.
- Export the test data set that was built by hand, along with record owners and relationships, using a data export tool or the CLI.
- Screenshot or note settings that cannot be exported, such as email deliverability and sharing choices.
- Record the list of active users and the permission sets assigned to them.
- Store secrets in the team vault, never in the capture file.
- Commit any unretrieved metadata changes that exist only in the sandbox, or confirm they are disposable.

**4. Announce and freeze.** Tell every user and integration owner the day and time of the refresh. Ask developers to deploy or park work in progress. Tell integration partners to pause traffic to the sandbox.

**5. Write the post-copy script.** Salesforce can run an Apex class automatically after a sandbox is created or refreshed. Use it for steps that are safe to repeat:

- Set sandbox endpoints and flags in custom settings or custom metadata.
- Create or update test users and assign permission sets.
- Seed a small, known set of test records.
- Reschedule jobs that the sandbox should run.
- Write a log record or send a short summary so you can see what ran.

Write it so that running it twice does no harm, and keep it free of secrets. Test the script in a scratch sandbox before relying on it. The script runs as a specific user, so confirm that user has the access it needs. Remember that the script runs in a context with governor limits, so keep seed data small and load larger sets with a separate step.

**6. Refresh, then do the manual steps.** After the sandbox is available, work through an ordered list:

1. Log in and confirm which org you are in from the instance and the name in the header.
2. Confirm the post-copy script ran and read its log.
3. Re-enter secrets for named credentials, external credentials and connected apps from the vault.
4. Check email deliverability. Sandboxes start with email restricted to system messages, so decide on purpose whether to open it up and for whom. Review user email addresses, because they are altered during a refresh so that test emails do not reach real people.
5. Review usernames. Sandbox usernames carry the sandbox name as a suffix, so integration users and single sign-on mappings need the new form.
6. Reapply sharing or setting choices that were noted in step 3.
7. Reload the test data set and spot check relationships and owners.
8. Reactivate or recreate scheduled jobs.
9. Update every partner system with the sandbox endpoint and credentials, then enable traffic.

**7. Verify.** Run a short verification list and record the result for each line: a named admin can log in, a named tester can log in with the right permissions, each integration completes one round trip, each scheduled job appears with the right next run, test data counts match expectations, and outbound email behaves as intended. Do not announce the sandbox as ready until every line has a result.

**8. Improve the routine.** Each refresh teaches you something. Add missed items to the inventory, move repeatable steps into the script, and keep the checklist next to the script in version control.

## Output format

```
Sandbox: [name, type, source org]
Refresh window: [date, owner, freeze notice sent]

Pre-refresh capture
- [item]: [where it lives, how exported, where stored]

Post-copy script
- [step]: [what it sets, safe to repeat yes/no]

Post-refresh steps (in order)
1. [step, owner, expected result]

Verification
- [check]: [pass / fail / not run, notes]

Unknowns and risks
- [item, why unclear, how to resolve]

Ready announcement: [who is told, when]
```

## Quality checklist

- Every org-specific setting is listed, with its source after refresh.
- Secrets are stored in a vault and appear nowhere in the capture file or script.
- Hand-built test data and sandbox-only metadata were exported or consciously discarded before the refresh.
- The post-copy script is safe to run twice and was tested elsewhere first.
- Steps run in a stated order, and each has an owner.
- Integration owners were told before the refresh and again after endpoints changed.
- Email behavior was decided on purpose, not left at whatever the refresh produced.
- Usernames, scheduled jobs and permission set assignments were checked.
- The verification list has a recorded result on every line.

## Common mistakes

- **Assuming settings survive.** A production endpoint copied into a sandbox can send test traffic to real systems. Overwrite endpoints before enabling any integration.
- **Forgetting secrets.** Credentials often need to be entered again, and nobody has the values at hand.
- **Leaving email wide open.** Test emails can reach real customers. Check the deliverability setting and the altered user emails.
- **Rebuilding by hand every time.** Manual restoration drifts. Move repeatable steps into the post-copy script.
- **Losing work in progress.** Changes made only in the sandbox disappear. Retrieve or deploy them first.
- **Skipping verification.** Teams find a broken integration days later during a test cycle. Run the short list the same day.
- **Putting large data loads in the script.** Limits apply. Seed a small set there and load the rest separately.

## Example prompts

- "We refresh our Developer Pro sandbox next Friday. Build the capture list and the ordered restore steps."
- "Our sandbox was refreshed this morning and the payment integration is failing. Walk me through what to check."
- "Help me design a post-copy script that sets endpoints, creates test users and reschedules our nightly job."
- "Write a verification list we can run after every refresh for logins, integrations and test data."
- "Review our current refresh routine and tell me what we are likely to lose."
