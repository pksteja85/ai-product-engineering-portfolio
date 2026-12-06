# How I Work with AI Agents

I use AI coding agents, including Replit Agent, to turn business requirements into working software. The agent supports implementation and investigation; I supply domain context, direct the work, review behavior, and decide what needs correction.

This guide draws on the projects documented in this portfolio. It describes my approach, not a claim that every historical task followed an identical process or received an independent audit.

## 1. Start with the business workflow

I begin with the user, the task, and the existing process—not a list of technologies. For legacy modernization, that includes understanding the current screens, business rules, and available APIs.

In Club360, I set a screen-by-screen modernization brief rather than asking for an entire business application in one prompt.

## 2. Give the agent a bounded task

I make the requested change concrete: what should work, which reference to follow, what can be reused, and what must remain untouched.

For the member-app redesign, I supplied an HTML reference, requested screen-by-screen matching, and asked for missing APIs to be identified for follow-up planning. The redesigned candidate remained separate from the existing PWA and Android build.

### Illustrative task brief

The following is a reusable example, not a verbatim historical prompt:

> Implement one member-facing screen using the supplied reference. Reuse the available member API. Identify unsupported fields instead of inventing real-looking member data. Keep the existing release unchanged. Report the checks performed, their results, and anything still unverified. Do not submit bookings or financial transactions during validation.

## 3. Reuse real APIs and expose gaps honestly

A polished interface is not evidence that a feature is implemented. I ask for the screen to be mapped to available services and for unsupported functionality to remain explicit.

In the member-app candidate, unavailable states were used instead of fabricated balances, identities, menus, or events presented as real. Room-search behavior was constrained by the existing API capability.

## 4. Review results against business meaning

Generated code can compile and still implement the wrong interpretation. I review the result against the business question and raise discrepancies for investigation.

In a Club360 collections export, grouping receipts by their original creator produced a different user attribution from the application report, which used the ledger-posting user. The investigation identified the distinction and the export was regenerated using the intended rule.

The lesson: correctness includes choosing the right business definition, not just producing valid output.

## 5. Keep verification claims specific

I distinguish between:

- A successful build or typecheck.
- An API responding correctly for the checked request.
- A browser flow behaving as expected.
- An Android package passing a harness check.
- A physical-device test or published release.

These checks establish different things. In the member-app work, a later candidate passing typechecking did not erase earlier errors in a separate workstream. Android harness checks did not establish physical-device success or full offline functionality.

## 6. Separate implementation from publication

A local change, a UAT integration, a sideloadable APK, and a published release are different outcomes. I keep those distinctions visible rather than describing every completed task as shipped.

Missing APIs, untested screens, and pending release steps belong in the project record—not hidden behind a finished-looking interface.

## What I contribute—and what the agent contributes

| My contribution | Agent support |
| --- | --- |
| Business context and requirements | Translating scoped requests into implementation |
| Scope, references, and constraints | Coding, configuration, and build preparation |
| Review feedback and discrepancy reports | Technical investigation and proposed corrections |
| Decisions about next steps | Running available checks and reporting limitations |

Agent reports are evidence to inspect, not a substitute for independent verification when stronger assurance is needed.

## Public portfolio boundaries

I share sanitized explanations, technical decisions, and clearly qualified evidence. This guide does not reproduce raw project chats, credentials, customer records, internal addresses, or signing material.

## Related case studies

- [Club360: legacy modernization and business-rule validation](../case-studies/club360.md)
- [Member application: API integration and Android delivery](../case-studies/member-app.md)

## My working principle

Use agents to accelerate implementation. Keep human responsibility for requirements, interpretation, review, and the decision to release.
