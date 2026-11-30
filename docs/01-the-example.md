# The example: one member, five steps

[Back to the README](../README.md) · [Next: who funds points](02-who-funds-points.md)

One small story carries the whole guide. It has one hotel, one bank partner and one member. Every step links to the page that explains the idea behind it, and each of those pages links back here.

All names and numbers are invented. Accounting is simplified.

![The cast and the three rules: hotel stay, card and free night](../assets/ex-1-rules.svg)

## The story at a glance

![Timeline of the example: a stay, a card purchase, a refund, a free night booking, a weekly card file, the free night stay and the month end](../assets/ex-2-timeline.svg)

![Who pays whom: the hotel pays in 10 dollars and is paid 80, the bank pays in 5 dollars and gets a 2 dollar credit, and the member earns and spends points](../assets/ex-3-money-flow.svg)

## Step 1: the stay earns points

Priya stays one night at the hotel and pays $200. She earns 2,000 points (10 points per $1). The hotel owes the program 5% of $200, which is $10. This bill from the program to the hotel is called charge out.

| Idea | Read more |
| --- | --- |
| Who pays for the points, and how the amount is worked out | [Who funds points](02-who-funds-points.md) |
| The ledger entry that records the earn | [Tracing a point](03-tracing-a-point.md) |
| Charge out as a process | [The processes](07-processes.md) |

## Step 2: the card earns points

Two days later Priya spends $500 on the Northwind Bank card. She earns 500 points (1 point per $1). Northwind pays the program $10 per 1,000 points, so it owes $5. Her balance is now 17,500 + 2,000 + 500 = 20,000 points.

| Idea | Read more |
| --- | --- |
| A bank partner funds points differently from a hotel | [Who funds points](02-who-funds-points.md) |
| What had to be set up to make this partner work | [Adding a partner](04-adding-a-partner.md) |

## Step 3: the refund and the booking cross

This is the step to read slowly. It is the only timing problem in the example.

- Day 4: Priya returns $200 of the card purchase. That should take back 200 points.
- Day 5: Priya books a free night. It costs 20,000 points, which is exactly her balance.
- Day 6: Northwind's weekly file arrives and reverses the 200 points.

![The same refund under two timings. With a weekly file the balance ends at minus 200. With near real time the booking is declined for being 200 points short](../assets/ex-4-batch-vs-realtime.svg)

With a weekly file, the program does not know about the refund on Day 5. It lets Priya spend 20,000 points, then finds on Day 6 that 200 of them were never really hers. The balance goes to minus 200, and the program must recover the $2 it owes Northwind as a credit.

With near-real-time data, the reversal posts on Day 4, her balance is 19,800, and the booking is declined or topped up before any damage is done.

Near real time does not remove the need for rules. A reversal can still land on an empty account, so decide in advance what happens (net it against future earns, pause the account, or write off small amounts).

| Idea | Read more |
| --- | --- |
| Reversals are new linked entries, never edits | [Tracing a point](03-tracing-a-point.md) |
| Why the weekly file was slow, and what to configure instead | [Adding a partner](04-adding-a-partner.md) |
| The batch versus near real time trade-off | [Implementing a platform](08-implementation.md) |

## Step 4: the free night is stayed and paid

Priya stays the free night later. The program owes the hotel $80, which works out to $4 per 1,000 points redeemed. A free night passes through five statuses between booking and payment.

![A free night saga with five statuses: held, confirmed, completed, calculated and settled, with a cancellation branch and a dispute branch](../assets/ex-5-award-saga.svg)

| Idea | Read more |
| --- | --- |
| Reimbursement and the status of a deferred transaction | [The processes](07-processes.md) |
| Disputes and cancellations | [Adding a partner](04-adding-a-partner.md) |
| Cost per 1,000 points redeemed | [Program health metrics](06-program-health-metrics.md) |

## Step 5: finance sees the whole picture

At month end, finance tallies what moved.

| Item | Amount |
| --- | --- |
| Money in from the hotel (step 1) | $10 |
| Money in from the bank (step 2) | $5 |
| Credit back to the bank (step 3) | minus $2 |
| Money out to the hotel for the free night (step 4) | $80 |
| Funding per 1,000 points, hotel | $5 |
| Funding per 1,000 points, bank | $10 |
| Cost per 1,000 points redeemed | $4 |

Funding per 1,000 points comes in above the cost per 1,000 points for both partners, so each point issued pays for itself with a little left over. Finance also has to account for points that are still outstanding, because each is a promise to deliver value later.

| Idea | Read more |
| --- | --- |
| How the books are closed and what is still done by hand | [The close and controls](05-close-and-controls.md) |
| The metrics behind the table | [Program health metrics](06-program-health-metrics.md) |
| Points as a liability | [Glossary](10-glossary.md) |
