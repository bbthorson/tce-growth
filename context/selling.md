---
title: "Selling with TCG"
layer: context
status: active
operationalizes: [axiom-1, axiom-2, axiom-3]
canonical_source: theory/01-foundation/00-tcg-constitution.md
---

# Selling with TCG

Start from what is happening in the deal, and find what to ask and which instrument to open. Read [brief.md](./brief.md) first. This page routes. The instruments in [`practice/`](../practice/) hold the method, and they govern where the two differ.

> [!IMPORTANT]
> **No live deal goes in this repository. It is public.** Keep account names, call notes and filled-in record sheets where the deal is worked. The decision-role map in the Consensus Ledger is private even from the buyer.

## Read the deal in five questions

The [Deal Triage Calculator](../practice/deal-triage-calculator.md) asks these in full. Ask them in order.

1. **Do they pay for this problem today?** Look for hours, tools, consultants or a workaround. Then look for what they have put into this purchase: a workflow map, a data sample, named staff time.
2. **Is the workflow settled?** Ask three people how the work is done. Three answers means it is not.
3. **Can they try it on real work without our engineers, learn of a bad fit in days, and walk away with nothing stranded?** Three yeses is plug-in. Any no is built-in.
4. **Which cost is in the way?** Take it twice: what discovery finds, and what the buyer expects.
5. **What will our spending show them, or do for them?** If the answer is neither, do not spend it. Name what repays it too.

Count named things and keep the list. Do not score the deal or add the costs together.

## What is happening, and what to do

Each row is a first hypothesis to check with the question beside it.

| What you see | Likely reading | Ask the buyer | Avoid | Open |
|---|---|---|---|---|
| Interest, and no effort from their side | They may not pay for the problem | "What does this cost you today, and who spends the time?" | More demonstrations | [Triage](../practice/deal-triage-calculator.md), Step 1 |
| "We're not sure what we need" | Search: the workflow is not settled | "Could three of your people walk me through how this works now?" | A proof of concept with nothing to run against | [Triage](../practice/deal-triage-calculator.md), Step 2 |
| "You all sound the same" | Search: cheap claims (claim 3) | "What would you need to see that a weaker vendor could not show you?" | More messages, more adjectives | [Friction Allocation Diagnostic](../practice/friction-allocation-diagnostic.md) |
| Good fit on paper, and no way in | Search: out of reach | "Who do you already buy through or trust on this?" | Heavier outbound | [Market Reading](../practice/00-market-reading.md), search ledger |
| The committee stalls and nobody says why | Either doubt that it will work here, or a role that loses by it (claim 2) | "If you were certain this would work here, what would still stop you?" | Proof offered to a role that loses, or champion work where they doubt the fit | [Triage](../practice/deal-triage-calculator.md), Step 4 |
| The champion loves it and the deal goes quiet | Consensus: sold to one person (claim 7) | "Who will have to work differently, and what will they say?" | Another demonstration for the champion | [Consensus Ledger](../practice/consensus-ledger.md) |
| A late objection from security, legal or procurement | Consensus: a role nobody mapped | "What does this role answer for, and what would settle it?" | Going around them | [Consensus Ledger](../practice/consensus-ledger.md) |
| The champion or sponsor leaves | Consensus reopened, or the mandate is gone | "Is this still funded, and who owns it now?" | Assuming the old agreement holds | [Consensus Ledger](../practice/consensus-ledger.md) |
| "Can you do 20% off?" | Often fear (claim 8), sometimes an approval threshold | "If the price were settled, what would still worry you?" and "Is there an amount where approval changes?" | A discount in answer to a fear | [Triage](../practice/deal-triage-calculator.md), Step 5 |
| "Let's do a pilot" | They expect an implementation cost they cannot check alone | "What would the pilot have to show, and who decides whether it did?" | A pilot with no way to fail | [Implementation Ledger](../practice/implementation-ledger.md), Test |
| "Our last project like this failed" | Implementation feared before signature | "What went wrong, and at which step would this one break?" | Reassurance | [Implementation Ledger](../practice/implementation-ledger.md), Map |
| Pressure to sign before discovery is done | Deferred work (claim 9) | "Which steps have we not looked at yet?" | Final pricing before the work is mapped | [Implementation Ledger](../practice/implementation-ledger.md) |
| We are asked to build before anything is signed | We are the exposed side (claims 11 and 12) | "What do you commit at the point where we start building?" | Unpaid custom work with no stop price | [Implementation Ledger](../practice/implementation-ledger.md), Stage |
| A fixed request for proposal | The specification is set from outside | "Which requirements can still move?" | Discovery that can change nothing | [Triage](../practice/deal-triage-calculator.md), Step 6 |
| Signed, and use is flat | Implementation: at risk already (claim 10) | "Who should be using this and is not, and at which step do they stop?" | Waiting for the renewal | [Adoption Review](../practice/adoption-review.md) |
| Renewal ahead, and they are pricing alternatives | Did it work here? (claims 10 and 11) | "Did the number we agreed on move?" | A discount to cover a missed outcome | [Adoption Review](../practice/adoption-review.md), section 3 |

If deals keep dying at the same stage for the same reason, stop working them one at a time and re-read the market with the [Market Reading](../practice/00-market-reading.md) (claim 5).

## What to offer in place of a discount

Offer something you would not offer if you expected to fail, and trade it for what the buyer knows about its own environment (claim 8).

- Capped overages.
- Remediation hours written into the contract.
- A guarantee tied to the buyer's own environment.
- Payment on proof, against acceptance criteria that can fail.
- A stage where either side can stop at a known price.

The last two belong on a built-in purchase. On a plug-in purchase, offer standard terms and a trial, and leave out the workshops and joint plans.

## Saying it to a buyer

| Our word | Say |
|---|---|
| Search cost | "Working out who is any good" |
| Consensus | "Getting your own people to agree" |
| Decision role | "Who signs off, and whose work changes" |
| Implementation | "Making it work here" |
| Built-in purchase | "Something we both have to build" |
| Walking through the failure (Test) | "If this went wrong in a year, what would have caused it?" |
| Stop point | "Where either of us can walk away, and what it costs" |

## What a session should produce

When asked to help with a deal, return these and keep them short.

1. The likely cost in the way, with the evidence for it and what would change the reading.
2. What nobody has checked yet, named as a gap.
3. The next one or two questions to ask, and whom to ask.
4. The next move, the claim behind it by number, and the instrument to open.

Mark what the buyer said, what was checked and what is a guess. If the buyer does not pay for the problem, say so and stop there.
