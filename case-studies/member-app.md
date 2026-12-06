# Member Application: Connecting a PWA and Android Build to Existing Business APIs

**Focus:** API integration · Member-facing UX · Android packaging · AI-assisted development  
**Tools and approach:** Replit Agent, PWA, member-specific APIs, Android build tooling

## Overview

This project extends a club-management backend with a member-facing experience. The work combines a progressive web application, Android packaging, and a later screen-by-screen interface redesign.

The central challenge was connecting the experience to available member APIs without relying on staff sessions or presenting unsupported sample data as real.

## My contribution

I directed the experience and integration requirements, supplied the visual reference, and requested screen-by-screen matching. Where APIs were missing, I asked for those gaps to be identified rather than silently simulated.

After confirming that login worked, I requested a sideloadable Android build for testing. Replit Agent supported implementation, configuration changes, build preparation, and documented checks.

## Product screenshots

These are captures of the existing applications, not generated mockups. Club branding is shown with approval. No sign-in was performed and no member records or financial details are displayed. Screenshots demonstrate the visible interfaces, not authenticated workflow correctness.

### Desktop

![Member portal desktop sign-in screen](../assets/screenshots/member-desktop.jpg)

*Actual member PWA at a desktop viewport, with empty input fields.*

### Narrow viewport

<img src="../assets/screenshots/member-mobile.jpg" alt="Member portal sign-in page and installation prompt at a narrow browser viewport" width="320">

*Browser capture of the PWA sign-in page and installation prompt. This is not a physical-phone test and does not depict the separate 15-screen UI candidate.*

## Sanitized architecture

This conceptual view summarizes the documented member-app connection to UAT. It is not an audited deployment map or a claim about the current production configuration.

```mermaid
flowchart LR
    PWA["Member PWA"] --> Gateway["Member gateway"]
    APK["Android-packaged member app"] --> Gateway
    Gateway -->|Member bearer authentication| API["Member-specific UAT APIs"]
    API --> Services["Profile and balance services"]
```

Boxes represent logical responsibilities, not necessarily separate processes or servers. The clients use member authentication rather than staff-session cookies. The Android build does not imply full offline operation or a published store release. The separate 15-screen UI candidate is intentionally omitted because it was not published as a replacement release. Replit Agent supports development and is not shown as a runtime dependency.

## Two distinct workstreams

### Existing PWA and Android build

The project history records an update connecting the member app to the designated UAT backend through its gateway. Reported checks covered backend readiness, member login, profile retrieval, and balance retrieval.

The integration preserved bearer-token authentication, omission of staff-session cookies, and the first-login password-change gate. No bookings or financial transactions were submitted during that verification.

A subsequent Android APK was prepared for sideloading. The records report signature verification and cold-launch, repeat-launch, offline-launch, and reconnection checks in an Android bridge test harness.

Those checks do not establish full offline functionality, successful physical-device testing, or a new Google Play release.

### Separate 15-screen UI candidate

A later task used an HTML reference to implement a separate candidate representing 15 screens.

The candidate kept member data connected to existing APIs and used clear unavailable states where backend support was missing. It avoided presenting fabricated balances, identities, menus, QR codes, or events as real.

Room search remained date-first and limited requests to one room to match the current API capability. Missing API areas were documented for follow-up planning.

That candidate did not replace the existing PWA/APK, change the backend, or publish a new release.

## Technical decisions that mattered

### Verify the environment rather than trust its name

A retained hostname contained wording that did not match its UAT designation. The integration work used the specified environment and checked readiness rather than inferring the environment from the hostname.

### Keep member authentication separate

The member client used member-specific bearer authentication instead of staff-session cookies.

This is a documented integration decision, not a claim that the entire system has undergone an independent security audit.

### Let API capability constrain the interface

A visual reference can depict functionality the backend does not support. Explicit unavailable states and an API-gap list prevented the candidate from implying that every designed screen had a working service behind it.

## Validation and limitations

The integration history reports successful read-only API checks. At that stage, the PWA build passed, but its typecheck still reported React errors in untouched UI components.

The later, separate candidate reportedly passed typechecking and its production build. Its sign-in preview was checked, but signed-in screens were not verified in a browser session.

These results apply to different workstreams. They must not be combined into a claim that the entire released application passed every check.

Customer data, operational URLs, signing material, and application source code are intentionally excluded.

## What this work demonstrates

- Integrating a member-facing client with an existing business backend.
- Directing AI agents using precise visual references and API constraints.
- Separating connectivity, authenticated behavior, packaging, and release verification.
- Documenting missing functionality instead of disguising it with demo data.

## Key takeaway

A convincing interface is not the same as a complete product. API coverage, authentication, device behavior, and release status each need their own evidence.

---

*Evidence basis: selected member-application and UAT project records from 4–5 December 2026. Builds, API checks, and device behavior were not rerun for this case study.*
