---
name: build-self-service-help-for-repeat-admin-questions
description: "Use when an admin keeps answering the same user questions and wants to turn them into in-app help: log repeat questions, group them, pick the right asset type (help text, guidance prompt, walkthrough, Knowledge article), build and place it, and review monthly."
license: MIT
metadata:
  title: "Build Self-Service Help for Repeat Admin Questions"
  category: "admin-config"
  author: "flowsprite"
  summary: "Turn recurring user questions into in-app help so users find answers without pinging the admin."
  tags: "self-service, in-app guidance, user adoption, help text, Lightning"
  version: "1.0"
  updated: "2026-12-13"
---
# Build Self-Service Help for Repeat Admin Questions

## When to use

- You answer the same how-do-I or why-can-I-not question for several users every week.
- A new feature, page layout or process went live and the questions started right after.
- Users misread a field name or picklist value and enter data in the wrong place.
- Onboarding of new hires depends on one admin explaining the same screens.
- Existing help text or articles are out of date and nobody knows which ones.
- You want to decide which kind of help fits a question before building anything.

## What you need

Ask for these first. If something is missing, proceed and list the assumption you made.

1. **Question source:** where questions arrive (chat, email, tickets, a shared inbox, a queue) and who can export or copy them.
2. **Audience:** which profiles, permission sets or roles ask, and whether they use Lightning Experience on desktop, mobile or both.
3. **Objects and pages:** the apps, objects and record pages where users get stuck.
4. **Help tools available:** whether the org has Knowledge enabled, which in-app guidance features are licensed and turned on, and who may create them.
5. **Owner and cadence:** who maintains the help and when the review happens.
6. **Language needs:** whether users need help in languages besides English.

## Process

### 1. Start a question log

Create a simple log, a custom object or a spreadsheet, with these columns: date, asker role, page or object, the question in the user's own words, the answer you gave, and the time it took. Record every repeat question for a few weeks. Do not try to fix things yet. The log is the evidence that tells you where to build.

### 2. Group by topic

Sort the entries into topics such as "what does this field mean", "why can I not edit this", "how do I do this task", "where do I find this". Count entries per topic and note the page involved. Rank by how often the topic recurs and how many users it affects. Pick the top handful only. Keep the set small so you can keep it current.

### 3. Decide whether the question is really a design problem

Before writing help, ask whether the question exists because of a configuration flaw. A confusing field label, a cluttered page layout, a required field with no explanation or a validation message that does not say how to fix the problem should be corrected at the source. Rename the label, reorder the layout, hide fields that a role never needs (Dynamic Forms can show fields only when a condition is true), or rewrite the error message. Help text is the fallback, not the first fix.

### 4. Choose the asset type for each topic

| Question pattern | Best fit |
|---|---|
| What does this field mean or what do I enter | Field help text (the small info icon beside the field) |
| A one-time notice about a changed process | In-app guidance prompt on the relevant page |
| A multi-step task done on one or two pages | Walkthrough or step-by-step prompts |
| A longer process, policy or exception rules | Knowledge article, linked from a prompt |
| A decision that depends on data | Validation message, picklist description or a Dynamic Forms section |

Keep help text short, a sentence or two. Put anything longer in an article and link to it from a prompt.

### 5. Draft the content

- Open with what the user is trying to do, then the answer.
- Use the labels users see on screen, not API names.
- Give an example value where a field has a format.
- State who to contact only when self-service truly cannot finish the task, and name a queue instead of a person.
- Write one answer per asset. If a draft covers three questions, split it.

### 6. Build and place it

- **Field help text:** edit the field definition and fill in the help text. Confirm the field is on the page layout or Dynamic Forms section users actually see.
- **In-app guidance:** create the prompt, set its location on the page, choose who sees it by profile, permission set or other audience rules, and set a start and end date for time-bound notices. Test that it displays for the intended users and not for others.
- **Walkthrough:** keep it short and tied to one task. Test every step in a sandbox or with a test user that has the target permissions.
- **Knowledge article:** give it a clear question-style title, a short summary and a topic category. Make sure the audience has access to the article channel you publish to.

Move changes through your normal deployment path. Help text lives on field metadata, so deploy it with the field. Check what your guidance tooling supports before assuming it deploys the same way.

### 7. Announce and verify

Tell the people who asked that the help exists and where it appears. Ask a few of them to try the task using only the help. If they still need you, revise the wording or the placement and test again.

### 8. Run the monthly review

Once a month, review the log and the assets:

- Which topics dropped off the log? Keep the asset if it still helps new users; retire it if the feature is gone.
- Which topics still appear? Rewrite the asset or move it to a more visible location.
- Which new topics appeared? Add them to the ranked list.
- Which assets reference renamed fields, retired processes or changed approvals? Update or remove them.
- Prompts past their end date should be deactivated or deleted.

Record each change with the date, the owner and the reason.

## Output format

```
Help plan: [org / app / audience]
Log period: [dates]   Entries reviewed: [count]

Topic ranking:
| # | Topic | Page or object | Recurrence | Root cause (design fix or help) |

Asset plan:
| Topic | Asset type | Location | Audience | Owner | Status |

Drafted content:
[Asset name]: [exact text, or article title and summary]

Placement notes: [layout, Dynamic Forms or guidance settings, audience, dates]
Test steps: [user, steps, expected result]
Review routine: [cadence, owner, retire and refine rules]
Assumptions: [licenses, language, access]
```

## Quality checklist

- Every asset traces back to logged questions, not to guesses.
- Design fixes were considered before help text was written.
- The asset type matches the question pattern.
- Help text is short, uses on-screen labels and contains no API names.
- Each asset sits on a page, layout or section that the audience actually sees.
- Audience and dates are set on every prompt, and a test user confirmed the display.
- Knowledge articles are published to a channel the audience can reach.
- A named owner and a review date exist for every asset.
- Retirement criteria are written down.

## Common mistakes

- **Building help for every question.** Cover the few that recur most. Every extra asset adds upkeep.
- **Treating help as a patch for a bad layout.** Fix the label, layout or error message first.
- **Long help text.** Users skip it. Link to an article for the detail.
- **Prompts shown to everyone.** Target by audience, or experienced users will dismiss and ignore guidance.
- **No end date on time-bound notices.** Old announcements stay on the page and teach users to ignore prompts.
- **Placing help on a field that is not on the layout.** Check the page the user really sees, including record types and Dynamic Forms conditions.
- **Skipping the review.** Stale help gives wrong answers and sends users back to the admin.
- **Testing only as an admin.** Admins see fields and pages that end users do not. Test as a user with the real profile and permission sets.

## Example prompts

- "Here is an export of three weeks of questions from our help channel. Group them by topic and tell me which to build first."
- "Users keep entering the wrong value in the Region field on Accounts. Should this be help text, a prompt or a layout change? Draft the text."
- "Write field help text for these fields in plain language, one or two sentences each."
- "Plan an in-app guidance prompt that tells sales users about the new approval step and expires at the end of the quarter."
- "Set up a monthly review checklist for our self-service help so outdated items get retired."

## Sources
Inspiration only, not evidence or endorsement.
- Post by @SalesforceBen: https://x.com/SalesforceBen/status/2131305483793207636
