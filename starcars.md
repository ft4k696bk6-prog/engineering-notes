[All notes](README.md) / Live product

# StarCars · Save the callback first

Someone browsing vehicles on a phone wants a call but may not have a model, budget or auction link yet. A long form makes all of those details prerequisites for starting the conversation.

**My role** · I designed the enquiry flow and connected the web application to the CRM. I used React, TypeScript, HTTP APIs and a database-backed CRM.

## The decision

I split the form at the first actionable request. Once the visitor submits a callback number, the team has a request it can act on. Further steps add vehicle preferences and an estimate to that enquiry.

```mermaid
flowchart TD
  A[Callback request] --> B[CRM enquiry]
  B --> C{More details?}
  C -->|Later| D[Ready for follow-up]
  C -->|Yes| E[Add vehicle and estimate]
  E --> D
```

## Where this gets difficult

A partial submission is valid. An update must preserve the initial request, and the operator must be able to tell an estimate from a confirmed quote. Auction fees, freight and taxes can all affect the final amount.

## What I verified

The site exposes the vehicle import calculator and enquiry flow. The form design supports a callback before all vehicle details are known. I have no controlled conversion comparison to report.

[Visit StarCars](https://www.star-cars.us/) · [View the project](https://bernecki.dev/en/case-studies/starcars) · [Test an interrupted enquiry](https://bernecki.dev/en/engineering/starcars/)

![Public StarCars vehicle import site](images/starcars.jpg)

_Public StarCars vehicle import site._

[Back to the collection](README.md) · [Scope and evidence](ABOUT.md)
