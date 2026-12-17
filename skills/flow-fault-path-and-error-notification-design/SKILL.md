---
name: flow-fault-path-and-error-notification-design
description: "Use when a record-triggered or screen flow needs fault paths, a shared log, a named failure owner and readable user messages, so that no flow failure passes unnoticed."
license: MIT
metadata:
  title: "Flow Fault Path and Error Notification Design"
  category: "flows-automation"
  author: "flowsprite"
  summary: "Add fault paths to record-triggered and screen flows so failures are caught, logged, routed to the right owner, and shown clearly to users."
  tags: "flow, fault path, error handling, logging, notifications"
  version: "1.0"
  updated: "2026-12-17"
---
# Flow Fault Path and Error Notification Design

## When to use

- A record-triggered or screen flow is going live and you want to confirm that no failure can pass unnoticed.
- Users report "An unhandled fault has occurred in this flow" or a cryptic error after saving a record.
- Admins learn about flow failures only when someone complains, and the flow error emails go to nobody in particular.
- You are standardizing how the flows in an org record and report errors.
- A flow calls an invocable action, a subflow or an external callout, and you need to decide what happens when it fails.

## What you need

Ask for these first. If something is missing, say which checks could not be done.

1. **The flow:** metadata file, canvas screenshot, or a step-by-step list of the elements in order.
2. **Flow type and trigger:** record-triggered (before-save or after-save), screen, autolaunched or scheduled, plus the object involved.
3. **Failure owners:** a named person, queue or team for each flow or area. A shared mailbox that nobody reads does not count.
4. **Logging location:** an existing log object, or permission to create one (a custom object or a platform event).
5. **Audience:** who sees the screen flow, and what they should be told and do next.
6. **A sandbox** where you can force failures on purpose.

## Process

### 1. Inventory the elements that can fail

- List the Get Records, Create Records, Update Records and Delete Records elements.
- List the actions: invocable Apex, subflows, email alerts, external service callouts and any other action element.
- Record for each one: the element API name, what it touches, and what usually makes it fail (validation rule, required field, record lock, missing access, callout error, governor limit).
- A before-save record-triggered flow can only contain a limited set of elements. Errors there often surface as a failed save for the user, so plan the message for that case.

### 2. Decide what a failure should do

For each element, choose one outcome before drawing anything:

- **Stop and roll back:** the record or screen action must not succeed unless this step does. Typical for the main save.
- **Log and continue:** the step is a side effect, such as a follow-up task, and the main work can still stand.
- **Retry or hand off:** the work moves to a queued item or an owner for manual repair.

Write the decision next to the element. An unhandled fault ends the interview and rolls back the transaction, so a "continue" choice must be built explicitly with a fault connector.

### 3. Design the log record

Build or reuse one log object so all flows write to the same place. Useful fields:

- Flow API name and version label
- API name of the element that failed
- Fault message, taken from the flow's fault message global variable
- ID of the record being processed (the triggering record's Id field or the relevant variable)
- Running user and the time of the failure
- Severity or status, and an owner lookup for follow-up
- Optional: the object name and a short text of the input values that matter

Keep the log object simple, and give it sharing and field access that admins can see. Do not store sensitive field values in the log text.

### 4. Build one reusable logging subflow

- Create an autolaunched subflow that takes the flow name, element name, fault message, record ID and severity as inputs, then runs a single Create Records for the log.
- Call it from the fault paths. Do not copy the same elements into each flow.
- Give the subflow its own fault path that does not call itself. If logging fails, the last resort is a notification, so a failed log never loops.
- The log write can be rolled back along with the transaction when the fault stops the whole save. When the outcome is "stop and roll back", write the log through a path that survives the rollback, such as a platform event that a separate subscriber turns into a log record. Confirm this behavior in your sandbox before you rely on it.

### 5. Connect the fault paths

- Draw a fault connector from the fault handle of each element in the inventory.
- Send the connector to the logging subflow, passing the fault message and the record ID.
- After logging, follow the outcome chosen in step 2: end the flow, continue the main path, or go to a message screen.
- When you need to know which element failed, do not fan many elements into one shared fault element. Pass the element name as an input so the log stays specific.

### 6. Notify a named owner

- Send the notification from the fault path or from a subscriber on the log record, so the rule lives in one place.
- Address it to a named owner or queue, stored in custom metadata or a field on the log, not typed into each flow.
- Include flow name, element name, record ID, the fault message and a plain next step. Do not paste full record contents.
- Check Process Automation Settings for who receives the standard flow error emails, and set it to someone who will read them. That email is a backstop, not the plan.
- When a flow can fail for many records at once, notify on a summary or a threshold so a bulk load does not send one email per record.

### 7. Show a readable message on screen flows

- After the fault connector, route to a display screen with plain wording: what did not work, whether the user's input was saved, and what to do next.
- Do not show the raw fault message to end users. Show a short message and a reference such as the log record number, so support can find the entry.
- Offer a clear way out: a Back button to correct input, or a Finish button when nothing can be fixed on screen.
- For record-triggered flows that stop a save, use a custom error message through the supported mechanism for the flow type, so the user sees a sentence and not a generic fault.

### 8. Test each path on purpose

In a sandbox, force every fault connector to fire at least once:

- Break a required field or trip a validation rule for Create Records and Update Records.
- Point a Get Records at data the running user cannot access.
- Use a test user without access to a field or object the flow writes to.
- Make a callout or invocable action fail with a bad endpoint or a mocked error.
- Run a bulk load that contains a mix of good and bad records.

For each test, confirm four things: the log record exists with the right element name and record ID, the owner got the notification, the user saw the readable message, and the data ended in the state chosen in step 2.

### 9. Hand over

- Record the owner, log location and test results in the flow description.
- Add the check "all data elements have a fault path" to your release checklist.

## Output format

```
Flow: [API name], [type], [object], [trigger]
Failure owner: [name or queue]
Log destination: [object or event]

Element inventory
| Element (API name) | Type | Likely failure | Outcome | Fault path built |

Log record fields: [list]
Notification: [recipient, content, trigger rule]
User message: [text shown on screen, or custom error text]

Fault path tests
| Element | How the failure was forced | Log OK | Owner notified | User message OK | Data state OK |

Gaps: [elements without a fault path, and why]
```

## Quality checklist

- The inventory lists the Get Records, Create Records, Update Records, Delete Records and action elements.
- Each element has a fault connector, or a written reason why not.
- Fault paths store the flow name, element name, fault message and record ID.
- A named owner receives notifications, and the recipient is not hard-coded in many places.
- Screen flow users never see a raw system message.
- The logging subflow cannot call itself in a loop.
- Fault paths were fired in a sandbox and the result written down.
- Bulk behavior was checked, so a failing load does not flood inboxes.

## Common mistakes

- **Ending the fault path without recording anything.** The error disappears and the data is wrong. Always log.
- **Relying on the default error email.** It goes to whoever is set up in settings, often nobody useful, and lacks business context.
- **Showing the fault message to users.** It is technical and may expose field names or data. Show a plain sentence and a reference.
- **Logging inside a transaction that rolls back.** The log vanishes with the failed save. Use a path that survives the rollback and prove it in a sandbox.
- **Copying fault elements into each flow.** The copies drift apart. Use one subflow.
- **Writing one log per iteration inside a loop.** Collect log records in a collection and create them once after the loop.
- **Skipping the tests.** A fault path that has never fired is an assumption.

## Example prompts

- "Here is my record-triggered flow on Case. List the elements that need a fault path and design the log record."
- "Build me a reusable logging subflow and show how each Update Records element should connect to it."
- "Our screen flow shows an unhandled fault to sales users. Write the error screen and the fault routing."
- "Help me choose who is notified when our order sync flow fails, and keep the alert from firing once per record in bulk loads."
- "Write the sandbox test plan that forces each fault path in this flow to fire."
