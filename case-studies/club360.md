# Club360: Modernizing a Windows Business Application with AI Agents

**Focus:** Legacy modernization · Business workflows · AI-assisted development  
**Tools and approach:** Replit Agent, React, API-led implementation, SQL-backed data

## Overview

Club360 began with a practical goal: bring an existing Windows club-management application to the web, screen by screen, while reusing existing backend APIs wherever available.

The challenge was not simply to recreate screens. It was to preserve established business workflows while introducing a consistent browser-based experience designed for multi-user operation.

## The business problem

The original requirements called for a React interface, SQL-backed data, consistent glassmorphic styling, user roles, and a super-admin panel. Existing APIs covered many—but not necessarily all—screens.

An incremental approach made it possible to scope each screen against its business requirements and available APIs rather than assume that a complete replacement could be generated in one pass.

## My contribution

I defined the modernization brief and the screen-by-screen approach, supplied business context, and directed Replit Agent through implementation and troubleshooting. I reviewed behavior and raised discrepancies for investigation.

AI agents supported coding and technical investigation. My role was to keep that work aligned with business requirements and distinguish plausible output from evidence of correct behavior.

## Product screenshots

These are captures of the existing applications, not generated mockups. Club branding is shown with approval. No sign-in was performed and no member records or financial details are displayed. Screenshots demonstrate the visible interfaces, not authenticated workflow correctness.

![Club360 staff sign-in screen](../assets/screenshots/club360-desktop.jpg)

*Actual UAT staff sign-in screen with empty login fields. No authenticated operations are demonstrated by this image.*

## Sanitized architecture

This conceptual view summarizes the application relationships described in the project records. It is not an audited deployment map.

```mermaid
flowchart LR
    Staff["Staff and administrators"] --> Web["React web interface"]
    Web --> API["Business API layer"]
    API --> Data[("SQL-backed business data")]
    Legacy["Existing Windows workflows"] -.->|Requirements and API reuse where available| API
```

The dotted link represents modernization input and potential API reuse, not a verified runtime connection from the Windows application. The API and data layers are logical groupings, not claims about individual servers, databases, or a uniform implementation across every module. Separate live and UAT projects are documented; their physical deployment topology is intentionally not depicted. Replit Agent supports development and is not shown as a runtime dependency.

## Implementation approach

### Establish a shared web foundation

The initial project records describe a React application shell with a dashboard, member directory, and administration view. The foundation used an OpenAPI-first contract, generated React hooks, and PostgreSQL/Drizzle-backed data.

That description applies to the initial foundation. It is not a claim that every subsequent module uses the same implementation or that every legacy API has been integrated.

### Deliver around operational workflows

Later project records cover member management and linked workflows involving check-ins, sales, billing, and room bookings. Separate live and UAT projects were maintained.

The product remains an ongoing modernization effort. This case study does not claim complete legacy feature parity or a verified automated release pipeline.

### Check business meaning as well as technical output

A collections-export investigation provided a useful example of the review process.

The export grouped receipts by their original creator, while the application report attributed them to the user recorded on the ledger posting. A receipt could therefore appear under different users even when it was present in the combined export.

The investigation identified the attribution mismatch, and the export was regenerated using the application report's rule.

This was an export/report reconciliation issue—not evidence of missing funds or a defective application report. The lesson was that a valid query can still answer the wrong business question.

## Evidence and limitations

The project history documents an initial working web foundation, later operational reporting work, and the attribution investigation described above.

These are historical project records, not a fresh independent audit of the current deployment. No measured claims are made about time savings, user adoption, uptime, revenue impact, complete role enforcement, or completion of the legacy migration.

Customer data, financial figures, internal addresses, and commercial application source code are intentionally excluded.

## What this work demonstrates

- Translating an established business application into scoped implementation tasks.
- Directing AI agents with domain requirements and concrete review feedback.
- Separating interface behavior, API behavior, and business-rule correctness.
- Investigating discrepancies instead of accepting plausible generated results.

## Key takeaway

AI agents can accelerate implementation, but the builder still needs to define the business rules, review assumptions, and validate that the software answers the right question.

---

*Evidence basis: selected project records from August–December 2026. Current code and deployment behavior were not independently retested for this case study.*
