[All notes](README.md) / CRM implementation

# Re-Energy System · From enquiry to quote

An enquiry about an energy installation can arrive before the customer knows the appropriate system size. The person preparing a quote needs both the original request and the missing details.

**My role** · I mapped the process with the operating team and implemented the handoff in B-CRM. The rollout used web forms, a TypeScript CRM, PostgreSQL and email integration.

## The decision

I kept qualification and quoting separate. A team member can follow up on missing inputs while the original request stays visible. When enough information is available, the team can prepare a price and review the offer before sending it.

```mermaid
flowchart TD
  A[Website enquiry] --> B[Assigned case]
  B --> C{Enough detail?}
  C -->|No| D[Clarify requirements]
  D --> C
  C -->|Yes| E[Prepare and review quote]
```

## Where this gets difficult

The calculator can produce a number before the team has checked the assumptions behind it. The review step gives the operator a chance to resolve missing scope before the customer receives an offer.

## What I verified

The CRM was implemented for Re-Energy. The linked case study describes the handoff and the separate B-CRM demo illustrates the interface. No customer data or revenue figures are included.

[Read the rollout](https://bernecki.dev/en/projects/reenergy-crm) · [Explore the CRM demo](https://demo-crm.bernecki.dev/)

![Re-Energy System public enquiry page](images/re-energy.jpg)

_Re-Energy System public enquiry page._

[Back to the collection](README.md) · [Scope and evidence](ABOUT.md)
