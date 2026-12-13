[All notes](README.md) / Internal tests and public simulation

# B-AI · When should an AI assistant stop?

A customer asks how much car detailing costs. The team needs the car model and the type of service before it can quote. A confident answer with a made-up price would create more work than the original enquiry.

**My role** · I built the inbox and draft workflow and designed the review step. The work involved Python, message APIs and a web demo built with React.

## The decision

I made the proposed reply a separate item that a person can review. When a request lacks context, the useful output is a question. The demo asks for the missing vehicle details and leaves the message unsent.

```mermaid
flowchart TD
  A[Customer enquiry] --> B[Draft reply]
  B --> C{Human review}
  C -->|Needs changes| B
  C -->|Accepted in demo| D[Simulated approval]
```

## Where this gets difficult

Reading a message, producing a draft and delivering it are separate operations. A test that confirms a draft was saved cannot establish channel coverage or delivery. The interface needs to make that distinction visible to the reviewer.

## What I verified

An internal run saved reply and social drafts with partial channel coverage. The public simulation reaches the review state with sample data. Autonomous delivery across all channels remains unverified.

[Run the simulation](https://bernecki.dev/en/case-studies/b-ai#demo) · [Read the test notes](https://bernecki.dev/en/case-studies/b-ai)

![Public B-AI simulation showing an unsent reply awaiting review](images/b-ai.jpg)

_Public B-AI simulation showing an unsent reply awaiting review._

[Back to the collection](README.md) · [Scope and evidence](ABOUT.md)
