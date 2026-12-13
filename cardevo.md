[All notes](README.md) / Wallet product

# Cardevo · Preview or issued pass?

A customer scans a QR code at the counter. They need to know whether the card on screen is ready to save. A visual preview can look just like an issued pass.

**My role** · I co-developed Cardevo and worked on the enrolment experience for Apple Wallet and Google Wallet. My work included TypeScript, React, Next.js and Wallet integrations.

## The decision

I kept a preview state for cases where a pass is unavailable. The customer can still see the design. The interface only offers the Wallet action when the corresponding pass is available.

```mermaid
flowchart TD
  A[QR entry] --> B{Pass available?}
  B -->|Yes| C[Wallet action]
  B -->|No| D[Preview only]
  C --> E[Customer decides whether to save]
```

## Where this gets difficult

A successful page load tells us that the design rendered. It cannot tell us whether the customer saved the pass. Treating every view as a completed enrolment would make the product misleading.

## What I verified

The public product presents QR enrolment and both Wallet options. A preview is not counted here as a saved card. This review did not issue a pass or change a customer account.

[Visit Cardevo](https://cardevo.pl/) · [Read the product walkthrough](https://bernecki.dev/en/case-studies/cardevo)

![Cardevo public website with sample loyalty cards](images/cardevo.jpg)

_Cardevo public website with sample loyalty cards._

[Back to the collection](README.md) · [Scope and evidence](ABOUT.md)
