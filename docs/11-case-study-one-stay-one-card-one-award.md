# Case study: one stay, one card and one award night

[Back to the README](../README.md) · [Previous: limits and sources](10-limits-and-sources.md)

This case follows an invented member through an invented hotel program. It shows how the concepts in the earlier docs behave over time, and what changes when data moves in near real time instead of in batches.

Every name, rate and number here is made up. The accounting is simplified for teaching. The batch-versus-real-time reasoning is a worked example, not a finding from the source documents, although it lines up with the target capabilities those documents describe: near real-time feeds, a single status from creation to settlement, and flexible charge-out timing.

## The cast and the rules

![The cast: Harbourlight Rewards, Harbourlight Marina hotel, Northwind Bank and the member Priya, with the earn, funding and feed rules used in the case](../assets/case-1-cast.svg)

Priya is an elite member with 13,000 points. She has a Northwind Bank co-brand card and is about to stay three nights at a franchised hotel. The program, hotel and bank are all fictional.

## The story in one view

![Timeline of eleven events from a card purchase on Nov 20 to the award night on Jan 16, with four rows shaded where batch timing causes trouble](../assets/case-2-timeline.svg)

Read the shaded rows. The hotel's stay data arrives two days late, which collides with the month-end close. Later, a card refund arrives after Priya has already booked an award night. Both are timing problems, not rule problems.

## Act 1: earning

Three entries add points to Priya's account. The ledger records each one, and each has a different funder.

![Priya's ledger from the 13,000 opening balance, through three earn entries, an award hold and a reversal, ending at minus 1,000](../assets/case-3-ledger.svg)

| Earn entry | Points | Who pays | How the money is worked out |
| --- | --- | --- | --- |
| Card spend of $1,500 | 3,000 | Northwind Bank | 3,000 points at $10 per 1,000 = $30 |
| Stay base earn on $600 | 6,000 | The hotel owner | 8% of $600 = $48, billed through charge out |
| Elite bonus | 3,000 | The program | No funding. If redeemed, it costs about $18 at $6 per 1,000 |

What this teaches:

- Charge out. The hotel and the bank pay in for the points earned through them. See [who funds point creation](01-who-funds-points.md).
- Linked entries. The bonus is tied to the base entry. If the stay were cancelled, both would reverse together. See [tracing a point](02-tracing-a-point.md).
- An immutable ledger. Nothing is edited later. Corrections arrive as new entries that point back at the old ones.

## Act 2: the month-end cut-off

![A late nightly feed means a stay completed on Nov 30 is posted on Dec 2, so finance books a manual $48 accrual; an event posted at checkout avoids it](../assets/case-4-cutoff.svg)

Priya checks out on November 30. The hotel's nightly feed is sent that night but loads on December 2. The November books close on December 3, so finance finds a stay that happened in November and is not yet in the loyalty platform. It books a manual accrual of $48 for the funding earned but not yet billed.

This is the same pattern as the "unprocessed stays accrual" described in [the close and controls](04-close-and-controls.md).

Real-time implication: if the platform records the stay at checkout, the $48 shows up in November on its own and the manual entry disappears. A cut-off rule is still needed for events that arrive late anyway.

## Act 3: the refund that arrives late

![Side by side, a weekly file lets Priya book 25,000 points on Dec 10 and leaves a minus 1,000 balance on Dec 11, while near real-time reverses the points on Dec 8 and blocks the over-booking](../assets/case-5-refund.svg)

On December 8 Priya returns a $500 purchase on her Northwind card. That should reverse 1,000 points. Under a weekly file, the platform learns about it on Friday, December 11. By then she has booked a 25,000-point award night on December 10 using points that no longer exist. The balance drops to minus 1,000 and Northwind owes a $10 credit.

Real-time implication: the reversal posts on December 8, the booking sees a 24,000 balance, and the gap is caught before the award is made.

Real time does not remove the need for rules. A reversal can still land on an empty account. Decide in advance what happens:

- Net it against the next earn.
- Hold the account until the balance is repaired.
- Write it off below a threshold, with a record of the decision.

The rule belongs in the ledger's configuration, not in someone's inbox. See [adding a partner](03-adding-a-partner.md) for what should be configurable.

## Act 4: the award night

![An award night saga with five statuses: held, confirmed, completed, calculated and settled, with a cancellation and a dispute branch](../assets/case-6-saga.svg)

An award night is a saga, meaning a transaction whose fulfillment is deferred. The points are held on December 10. The stay is on January 16. The hotel is paid after that. In between, the transaction needs a status at every step.

- Held and confirmed: the 25,000 points are reserved and linked to the booking.
- Completed: the hold becomes a final redemption entry.
- Calculated: the hotel is owed $150. That is $6 per 1,000 points, the program's cost per 1,000 points redeemed.
- Settled: the payment is matched to the invoice record.

Two things can go wrong. A cancellation before arrival releases the hold. A dispute over the amount goes to a queue with a status, which is the dispute capability described in [adding a partner](03-adding-a-partner.md).

## Act 5: did the program make money?

![Bar chart of funding per 1,000 points against a cost of $6 per 1,000, with an expected margin of $16.80](../assets/case-7-economics.svg)

The metrics from [program health metrics](05-program-health-metrics.md) can be read directly from the story.

| Measure | Value in the story |
| --- | --- |
| Funding per 1,000 points, hotel base earn | $8.00 |
| Funding per 1,000 points, hotel stay with bonus | $5.33 ($48 across 9,000 points) |
| Funding per 1,000 points, card earn | $10.00 |
| Funding per 1,000 points, all 12,000 points | $6.50 |
| Cost per 1,000 points redeemed | $6.00 |
| Points per night | 25,000 |
| Reimbursement per award night | $150 |

The elite bonus is the quiet margin eater. Taken alone, the stay brings in less than the cost of the points it creates, because the bonus points carry no funding. Across the whole story the program is still ahead, by $0.50 per 1,000 points before breakage.

Adding an assumed 85% ultimate redemption rate, the expected cost of the 12,000 points is 10,200 points at $6.00 per 1,000, which is $61.20. Against $78.00 of funding, the expected margin is $16.80 before overheads. The 85% is invented. A real program takes it from actuarial work.

## What changes with near real time

![Table comparing batch and near real-time for points posting, month end, card refunds, hotel funding view, liability and reconciliation, with a new risk for each](../assets/case-8-realtime-compare.svg)

Moving to near real time helps most where timing created manual work: accruals, reversals and reconciliation. It adds its own failure modes:

- Duplicate events. The same stay or refund can arrive twice. The ledger needs a way to recognize and ignore a repeat.
- Out-of-order events. A reversal can arrive before the earn it reverses. The ledger needs to hold it until the original appears.
- Partial failure. A stay posts but the funding calculation fails. Each step needs a status so that something can be retried.
- Corrections, not edits. Fixes must be new linked entries, or the audit trail breaks.
- Controls on the sync. Where a core loyalty platform and a finance layer both exist, the link between them needs preventive and detective checks.
- Cost and scope. Near real time is more expensive than a nightly file. Not every feed needs it. A weekly partner file may be fine for slow-moving, low-value flows.

A reasonable rule of thumb from this example: speed up the flows where a late event leads to a wrong balance or a manual accrual, and leave the rest on a schedule.

## Concepts by act

| Act | Concepts met | Read more |
| --- | --- | --- |
| 1. Earning | Charge out, funding sources, linked entries, immutable ledger | [Who funds points](01-who-funds-points.md), [Tracing a point](02-tracing-a-point.md) |
| 2. Month-end | Accruals, cut-off, unprocessed stays | [Close and controls](04-close-and-controls.md) |
| 3. Late refund | Reversals, related transactions, configurable rules | [Adding a partner](03-adding-a-partner.md) |
| 4. Award night | Saga, reimbursement, disputes | [The 15 processes](07-processes.md) |
| 5. Economics | Funding per point, cost per point, redemption rate | [Program health metrics](05-program-health-metrics.md) |

## Try it yourself

<details>
<summary>1. If the hotel funding rate were 10% instead of 8%, would the stay with bonus cover its cost?</summary>

Funding would be 10% of $600 = $60. For base earn alone that is $10.00 per 1,000 points. With the 3,000 bonus points included, it is $60 for 9,000 points = $6.67 per 1,000, which is above the $6.00 cost. The higher rate covers the bonus.
</details>

<details>
<summary>2. In the real-time version, how many points is Priya short on December 10, and what does the batch version cost?</summary>

She is 1,000 points short, since the balance is 24,000 and the award needs 25,000. In the batch version those 1,000 points are redeemed without a funder. Northwind owes a $10 credit, and the program still pays the hotel $150 for the night.
</details>

<details>
<summary>3. What would you ask the hotel to confirm that the $48 accrual is right?</summary>

The folio total, which part of it is eligible spend, the funding rate in force on the stay dates, and that the stay completed before the cut-off.
</details>

<details>
<summary>4. Where would you put the rule for a reversal larger than a member's balance?</summary>

In the ledger's configuration, set by partner and transaction type, with the choice logged on the entry. That keeps the decision visible to audit and avoids a different manual workaround for each partner.
</details>
