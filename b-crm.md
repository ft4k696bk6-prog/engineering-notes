[All notes](README.md) / Deployed CRM and separate demo

# B-CRM · Make ownership visible

A new enquiry can be visible to a whole team while nobody is responsible for it. A useful dashboard has to answer two questions quickly. Who owns this case, and what happens next?

**My role** · I built the CRM workflows, team views and guided demonstration using TypeScript, Next.js, PostgreSQL and Supabase.

## The decision

I gave unassigned work a visible place in the dashboard. Assignment and follow-up are distinct steps. A manager can see the queue while the person taking the case can plan the next action.

```mermaid
flowchart TD
  A[Enquiry] --> B{Owner assigned?}
  B -->|No| C[Unassigned queue]
  C --> D[Assign a teammate]
  B -->|Yes| E[Plan follow-up]
  D --> E
```

## Where this gets difficult

A realistic walkthrough needs enough state to explain the work. I separated demo records from the operating workspace so visitors can explore the interface without seeing customer records.

## What I verified

The guided demo shows different counts for assigned and unassigned enquiries and a walkthrough of the team view. The figures in the screenshot are sample data.

[Open the demo](https://demo-crm.bernecki.dev/) · [View the walkthrough](https://bernecki.dev/en/case-studies/b-crm)

![B-CRM admin dashboard with sample records and a guided tour](images/b-crm.jpg)

_B-CRM admin dashboard with sample records and a guided tour._

[Back to the collection](README.md) · [Scope and evidence](ABOUT.md)
