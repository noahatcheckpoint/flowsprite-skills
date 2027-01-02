---
name: named-credential-integration-setup
description: "Use this skill to move outbound callouts off hard-coded endpoints and stored secrets onto named credentials and external credentials, with access granted by permission set, so the same Apex runs in each sandbox and in production."
license: MIT
metadata:
  title: "Named Credential and External Callout Setup"
  category: "devops-release"
  author: "flowsprite"
  summary: "Set up outbound integrations with named credentials, external credentials and permission-based access so secrets stay out of code and deploy cleanly."
  tags: "named credentials, callouts, integration, secrets, external credentials"
  version: "1.0"
  updated: "2027-01-02"
---
# Named Credential and External Callout Setup

## When to use

- A callout worked in one org and broke after a sandbox refresh or a deployment because a URL, token or username was typed into Apex or copied into a custom field.
- A code review found endpoint strings, API keys, passwords or bearer tokens in classes, custom settings, custom metadata or text fields.
- You are building a new outbound integration and want credentials kept out of code from the start.
- Integration users report authorization errors after a permission change, and nobody knows which access the callout depends on.
- You are preparing a multi-org rollout and need identical Apex in each sandbox and in production.

For inbound integrations (connected apps that call into Salesforce) or for the design of the external system's own security, use a different skill. This one covers outbound callouts from Salesforce.

## What you need

Gather these before starting. When an item is missing, continue and record the gap in the output.

1. **The callout code:** Apex classes that build outbound requests, flows with external actions, and any place an endpoint or secret might be stored. File contents are more useful as input than class names alone.
2. **The external systems:** the base URL for each environment (test and live endpoints usually differ), the authentication method the system expects, and which user or process makes the call.
3. **The environments:** the sandboxes and production the metadata moves between, and which of them must point at a non-live endpoint.
4. **Secret maintainers:** who may enter or rotate a secret after deployment. Secret values are entered in each org and do not travel in source.
5. **Deployment method:** change sets, a metadata source repository or packages.
6. **Existing tests:** whether callouts are already mocked.

## Process

**1. Inventory callouts and stored secrets.** Search for each place an outbound call or a secret can hide:

- Apex: string literals that start with a scheme, endpoint strings built by concatenation, authorization headers set by hand, and remote site references.
- Custom fields, custom settings and custom metadata holding tokens, keys, passwords or client secrets.
- Flows and other automation that call external services with a typed-in address.
- Documents, tickets and chat messages where someone pasted a secret. Flag these for rotation.

Record the location, the endpoint, the authentication style, the running user, and whether the value differs between orgs.

**2. Treat exposed secrets as compromised.** A secret found in code, a field or source control should be rotated once the new setup is live. Plan the rotation with the owner of the external system. Keep old secrets out of new documentation and tickets.

**3. Design the credential structure.** Salesforce separates where to call from how to authenticate:

- The **named credential** holds the endpoint URL and points to an external credential.
- The **external credential** defines the authentication protocol and holds one or more principals. A principal is the identity used to authenticate: either one shared identity for the org (a named principal) or a separate identity for each user (a per user principal).
- Access to a principal is granted through Permission Sets (or profiles) that list the principal under external credential principal access. A user without that access cannot complete the callout.

Choose a named principal for system-to-system calls and a per user principal when the external system must know the person. Choose the protocol the external system supports, such as OAuth, custom headers or basic authentication. Give both records the name of the system, and keep the same API name in every org so code never changes.

**4. Create the records in a sandbox.**

1. Create the external credential and its principal.
2. Enter the secret, or complete the OAuth authentication flow for the principal, in the org. The platform stores secret values encrypted and does not show them in plain text afterward.
3. Create the named credential with the endpoint and link the external credential.
4. Where the platform allows it, define extra headers or static parameters on the credential records instead of in Apex.
5. Keep header formulas simple. Use them only when a fixed setup cannot express the requirement.

**5. Grant access by permission set.** Create a dedicated permission set for each integration. Add the external credential principal access to it, plus any object or Apex class access the integration needs. Assign it to the running users: the integration user, or the people whose actions trigger the call. For calls made by automation, confirm which user context the platform uses and assign the set to that user. Use a permission set rather than a profile edit so the grant is visible and removable on its own.

**6. Replace hard-coded values in Apex.**

- Set the request endpoint to the named credential reference: the word callout, a colon, the credential name, then the path. The platform resolves the base URL and applies authentication.
- Delete code that reads a secret and sets an authorization header by hand, unless the credential cannot express the scheme.
- Keep the path and query in code only when they belong to the API contract. Move anything that varies per environment into the credential.
- Remove the old custom fields and settings once nothing reads them, after a dependency check for references.

Make one callout change per commit so each can be reviewed and reverted separately.

**7. Test with a mock and a live call.**

- Apex tests cannot make real callouts. Write a mock class that implements the platform callout mock interface, register it in the test method before the callout runs, and assert on the request that was built and on how the response is handled.
- Cover a success response, a client error, a server error, a timeout and an empty body.
- Meet the platform coverage minimum for deployed Apex, and judge the tests by whether each response path changes an assertion.
- Then make a live call in a sandbox against the external system's test endpoint, as a user who holds the permission set. Repeat as a user who lacks it and confirm the failure is clear and handled.

**8. Deploy and verify per environment.** Deploy in this order: external credential and named credential, permission set, then the Apex and flows that use them. Metadata carries the structure; secrets and principal authentication must be entered again in the target org. After deployment, set the production endpoint on the named credential if it differs, authenticate the principal, assign the permission set and run one low-risk live call. Validate against the real target before the real deploy.

**9. Document ownership.** For each integration record the external system, credential names, permission set, who rotates the secret, the rotation schedule, and what breaks if the secret expires. Write down the follow-up after a sandbox refresh: principal authentication and secrets usually need to be entered again.

## Output format

```
Scope: [orgs, code and automation reviewed]

Callout inventory
- [location]: [endpoint], auth: [style], runs as: [user], differs per org: yes/no

Exposed secrets
- [location]: [what], rotation owner: [name or role]

Credential design
- [system]: named credential [name], external credential [name], principal type [named/per user], protocol [type]

Access
- [permission set]: [principals, other access], assigned to [users or groups]

Code changes
- [component]: [what was replaced]

Tests
- [test class]: [mock responses covered]; live check: [result]

Deployment plan
- [ordered steps, manual secret entry per org]

Open questions: [missing inputs]
```

## Quality checklist

- Each callout and stored secret found is listed with a decision.
- No endpoint or secret remains in Apex, custom fields, settings or metadata.
- Each named credential points to an external credential with the right principal type.
- Access is granted by a dedicated permission set, and a user without it was tested.
- Apex references the named credential, and no code sets an authorization header from a stored secret.
- Tests mock success, error, timeout and empty responses, and coverage meets the platform minimum.
- A live sandbox call succeeded against a non-live endpoint.
- Secret entry and authentication steps are written for each org, including after a refresh.
- Exposed secrets have a rotation owner and date.
- Ownership and rotation are documented.

## Common mistakes

- **Moving the secret into another field.** A hidden field, setting or metadata record is still storage in org data. Keep secrets in the external credential.
- **Expecting secrets to deploy.** Metadata carries the structure only. Plan manual entry or authentication in each target org.
- **Forgetting the permission set.** The credential exists but users get authorization errors. Grant principal access and assign the set.
- **Granting access through a broad profile.** The grant is hard to audit and hard to remove. Use a dedicated permission set.
- **Different API names per org.** Code then needs a branch for each org. Use one name everywhere and vary only the endpoint value.
- **Testing only with a mock.** A mock proves your parsing, not the connection. Run a live sandbox call as well.
- **Skipping rotation.** A secret that sat in code stays exposed until it is replaced.
- **Forgetting flows.** Automation with typed-in addresses keeps the same problem.
- **Ignoring the running user.** Scheduled and asynchronous work runs as a specific user, and that user needs the access.

## Example prompts

- "Scan these Apex classes for hard-coded endpoints and tokens, and list what should become named credentials."
- "Design an external credential and named credential for a billing API that uses OAuth, with a permission set for the integration user."
- "Rewrite this callout class to use a named credential and add mock tests for a success, a server error and an empty body."
- "Give me a deployment and post-deployment checklist so the credential works after a sandbox refresh."
- "Users get an authorization error calling our shipping service after a permission change. Help me find which access is missing."
