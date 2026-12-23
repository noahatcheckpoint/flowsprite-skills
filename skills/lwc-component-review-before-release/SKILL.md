---
name: lwc-component-review-before-release
description: "Use before releasing a Lightning Web Component to production. It reviews data access, error handling, cacheable settings, events, accessibility and reactivity, then produces a ranked issue list with fixes and a JavaScript unit test set for rendering, events and failed server calls."
license: MIT
metadata:
  title: "Lightning Web Component Review Before Release"
  category: "apex-code"
  author: "flowsprite"
  summary: "Review a Lightning Web Component for data access, error handling, accessibility, reactivity pitfalls and Jest coverage before it ships to production."
  tags: "LWC, code review, Jest, accessibility, wire adapters"
  version: "1.0"
  updated: "2026-12-23"
---
# Lightning Web Component Review Before Release

## When to use

- A Lightning Web Component is about to be deployed and nobody has reviewed the JavaScript, template or Apex it calls.
- A component shows a blank panel, a spinner that never ends or a raw error object when the server call fails.
- The network tab shows the same server call firing several times for one page load.
- An accessibility pass is due and the component has icon buttons, custom inputs or dialogs.
- A component has no unit tests, or its tests only check that it renders.
- You are approving a pull request from another developer and need a repeatable order to read it in.

## What you need

Ask for these first. If something is missing, review what exists and mark each assumption.

1. **The component bundle:** the JavaScript class, the HTML template, the stylesheet and the meta file with its targets and exposed properties.
2. **The Apex it calls:** every method imported by the component, with its sharing keyword and whether it is marked cacheable.
3. **Where it runs:** record page, app page, Experience site, flow screen or utility bar. The target changes which users reach it.
4. **Who uses it:** the profiles and permission sets involved, so you can judge what a user without access sees.
5. **Existing tests:** the unit test files, if any, and how the team runs them.
6. **Intended behavior:** what the user should see while loading, on success, when there is no data and on failure.

## Process

**1. Read the bundle and map it.** List the public properties, the data sources, the events dispatched and the events handled. Note which template elements are interactive. This map drives every later step.

**2. Check data access.** For each data source decide whether the right tool was used.
- Reading a single record or a list through the platform record adapters is preferred over a custom Apex method when the adapter covers the need, because the platform handles caching and sharing.
- A custom Apex method used with the wire service must be annotated cacheable. Cacheable methods cannot perform DML, so any method that writes data must be called imperatively and must not be cacheable.
- Imperative calls belong in response to a user action or a lifecycle event with a clear reason. A call placed in a lifecycle hook that reruns, or inside a loop, is a source of redundant server traffic.
- Confirm the wired parameters are reactive only where intended. A wired property fed by a changing value reruns the call each time the value changes.
- Check the Apex side: sharing keyword, user-mode queries or explicit permission checks, and a limit on the rows returned.

**3. Check error handling.** Every wire result and every imperative call needs a failure path.
- The wire result has both a data and an error branch. Handle both, plus the moment before either arrives.
- Imperative calls use a catch block or a rejection handler. An empty handler is a defect.
- Convert the error into readable text. The raw error object has nested fields for Apex, field-level and network failures, so write one reducer that returns a message string and reuse it.
- Show the failure to the user with a toast, an inline message or an error state in the template. Logging to the console alone is not display.
- Turn off the loading indicator in all outcomes, including failure.

**4. Check cacheable settings and refresh.** If data is cached and the user edits it elsewhere, the component may show stale values. Confirm the component refreshes its wired data after its own saves, and decide whether the stale case matters for the page. Do not remove the cacheable setting just to force fresh data when a refresh call solves it.

**5. Check reactivity pitfalls.**
- In current releases, fields are reactive when reassigned. Changing a property inside an object or array may not rerender when the object was frozen or came from a wire result; copy the value, change the copy and assign it back.
- Wire results are read-only. Mutating them throws or silently fails.
- Getters that build new arrays on every access cause extra rendering work; compute them once when the source changes.
- Template loops need a stable key on each repeated element, never the loop index when rows can reorder.
- Do not read template elements in the constructor; they do not exist yet. Use the rendered lifecycle hook and guard against running setup more than once.

**6. Check event handling.**
- Child components dispatch custom events with lowercase names and no spaces. Put data in the detail property and keep it a plain object.
- Bubbling and composed settings are off unless the design needs them. State why when they are on.
- Handlers added in code are removed when the component leaves the page.
- Parent handlers check what they receive before using it.

**7. Check labels and keyboard use.**
- Every input, select and button has a visible label or an accessible name. Icon-only buttons need an alternative text.
- Every action reachable by mouse is reachable by keyboard, in a sensible tab order. Clickable plain containers need a role, a focus stop and key handling, or should become real buttons.
- Dynamic messages, such as a save result or error, are announced through a live region or a component that does so.
- Color is never the only signal for status.
- Dialogs move focus in when they open, trap it while open and return it on close.
- User-facing text comes from custom labels when the org is translated.

**8. Rank the findings.** Sort into blocker (data loss, security gap, unhandled failure), major (redundant calls, keyboard trap, stale data) and minor (naming, style). Apply the fixes for blockers and majors directly, and list minors for the owner.

**9. Write unit tests.** Use the JavaScript test runner your project already has for these components.
- Render test: create the element, attach it, wait for rendering to settle and assert on visible text and attributes.
- Wire test: emit data through the wire test utilities and assert the list renders. Emit an empty result and assert the empty state. Emit an error and assert the error message shows.
- Imperative test: mock the Apex import, resolve it for success and reject it for a failed server call. Assert the loading state ends and the user sees the message.
- Event test: listen on the element, simulate the click, and assert the event name and detail.
- Accessibility test: run the accessibility check helper on the rendered element, and assert labels on the controls you found in step 7.
- Reset the DOM after each test so one test does not leak into the next.
- Remember that the unit tests do not replace running the Apex tests; the Apex it calls needs its own coverage.

**10. Run and confirm.** Run the tests, fix failures, then open the component in a sandbox as a user with the real permission set and as a user without access.

## Output format

```
Component Review: [component name]

Component map
- Properties: ...
- Data sources: ...
- Events in/out: ...

Findings (ranked)
| # | Severity | Area (data/error/cache/reactivity/events/a11y) | Location | Problem | Fix applied |

Apex dependencies
| Method | Cacheable | Sharing | Notes |

Unit tests
| Test file | Scenario | Asserts |

Not fixed
- [item, owner, reason]

Release decision
- Ready / Ready after [items] / Not ready, with the reason
```

## Quality checklist

- Every data source has a loading, success, empty and failure state.
- No Apex method that writes data is marked cacheable.
- Each imperative call has a failure handler that shows a message to the user.
- Wired and imported data is never mutated in place.
- Repeated template elements have stable keys.
- Each control has an accessible name and works from the keyboard.
- Custom events carry plain data and the bubbling choice is justified.
- Tests cover the happy path, an empty result and a failed server call.
- The component was checked in a sandbox with and without access.

## Common mistakes

- **Console-only errors.** The developer sees the failure; the user sees a blank screen.
- **Calling Apex imperatively for plain record reads.** The platform adapters already cache and respect access.
- **Marking a method cacheable to silence a warning.** If it writes data, it will fail at run time.
- **Editing a wire result.** Copy the data before changing it.
- **Index keys in loops.** Rows reorder and the wrong state follows the wrong row.
- **Icon buttons with no name.** Screen reader users hear only the word button.
- **Tests that only check rendering.** Failure paths and events stay unverified.
- **Skipping the Apex side.** A clean component calling an unbounded query still fails at scale.

## Example prompts

- "Review this Lightning Web Component before Friday's release and rank what you find."
- "My component calls Apex three times on load. Find out why and fix it."
- "Write unit tests for this component, including a rejected Apex call and an empty wire result."
- "Check this dialog component for keyboard and screen reader problems."
- "Here is a pull request with a new record page component. Walk it in review order and tell me if it can ship."
