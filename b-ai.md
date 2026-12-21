[All notes](README.md) / Customer service and CRM

# B-AI · A reply and a refund need separate approvals

A shopper asks where parcel 4821 is and wants a refund. The carrier has confirmed a delay. A support agent can acknowledge that delay immediately. Deciding whether to return the money requires a separate permission.

I built a [step-by-step engineering example](https://bernecki.dev/en/engineering/b-ai/) so you can test the handoff with sample data. Start with the delivery enquiry. Match it to a CRM case and put the proposed reply on hold. Then review it a second time.

## What should the queue count?

Two questions arrive together. Counting them as two independent customer cases creates a risk that two agents will answer the same message. Closing everything when the first reply goes out hides an unresolved refund. The example keeps one case and tracks the reply separately.

| Action | CRM cases | Unanswered messages | Refund |
| --- | ---: | ---: | --- |
| Match the enquiry and prepare a reply | 1 | 1 | Pending |
| Hold the draft, then review it again | 1 | 1 | Pending |
| Approve the wording | 1 | 1 | Pending |
| Confirm the simulated send | 1 | 0 | Pending |

![The delivery example after a simulated send, with one CRM case and zero unanswered messages](images/b-ai-delivery.jpg)

The counter reaches zero because the shopper has a reply. The team still owes them a decision. A real queue would need to show who owns that decision and when it is due.

## What I would test before connecting a live inbox

1. Replay the same incoming message. The CRM should retain the original case and assignee.
2. Change the wording after review. The previous approval should no longer apply.
3. Interrupt the connection after a send request. Reconcile the provider's status before retrying. Keep an unconfirmed reply visible to the team.
4. Sign in as someone who may reply but cannot issue a refund. Verify that permission at the point where money would move, independently of the inbox UI.

The public example runs locally with sample data. It sends no messages and moves no money. In a separate internal test I saved drafts with partial channel coverage. That test confirms draft creation only. Each provider needs a separate delivery check before rollout.

For a new workflow, the [workload calculator](https://bernecki.dev/en/services/digital-employees) lets you estimate how much time a shorter review would leave your team. Enter the monthly volume and the minutes a reviewer spends now and would still spend after the change. The estimate depends on those assumptions.

[Chat and dashboard walkthrough](https://bernecki.dev/en/case-studies/b-ai) · [Scope and evidence](ABOUT.md)
