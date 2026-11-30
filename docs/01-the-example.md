# The example: one member, one card, five steps

[Back to the README](../README.md) · [Next: who funds points](02-who-funds-points.md)

One small story carries the whole guide. It has one hotel, one bank partner and one member. The first three sections set the scene: how points are earned and burned, who is behind a co-branded card, and why a loyal member would want one. Then five steps follow the member through a stay, a card purchase, a refund and a free night. Every section links to the page that explains the idea behind it, and each of those pages links back here.

All names and numbers are invented. Accounting is simplified.

![The cast and the three rules: hotel stay, card and free night](../assets/ex-1-rules.svg)

## First, how a loyalty program earns and burns

Two words carry most of loyalty finance. Earn means points are created and given to a member. Burn means the member spends points on a reward and the points are retired.

![Who pays whom when points are earned and burned: the hotel and the bank pay the program, the program pays the hotel when points are redeemed, and the member pays the hotel and the bank for her purchases](../assets/ex-0-earn-and-burn.svg)

Every earn is paid for by someone. When Priya stays at the hotel, the hotel pays the program 5% of her room charge. When she uses the bank's card, the bank pays the program $10 for every 1,000 points she earns. The program collects cash at the moment points are created.

Every burn costs the program something. When Priya uses 20,000 points for a free night, the program pays the hotel $80, which is $4 per 1,000 points.

| Side | What happens | Who pays | In the story |
| --- | --- | --- | --- |
| Earn | Points are created | The hotel or the bank pays the program | Steps 1 and 2 |
| In between | Points sit in the member's balance | The program owes the member a reward later | Step 5 |
| Burn | Points are used and retired | The program pays the hotel | Step 4 |

Money in is $5 or $10 per 1,000 points, and money out is $4 per 1,000 points. That gap pays for running the program and covers points that are never used. Points that are earned but not yet burned are a promise, so finance carries them as a liability.

| Idea | Read more |
| --- | --- |
| Who pays for each type of point | [Who funds points](02-who-funds-points.md) |
| The ledger entries behind an earn and a burn | [Tracing a point](03-tracing-a-point.md) |
| Charge out and reimbursement as processes | [The processes](07-processes.md) |
| Liability and points that are never used | [Glossary](10-glossary.md) |

## The co-branded card: who is who

A co-branded card is a credit card issued by a bank with the hotel brand on it. Four parties are involved, and each gets something different out of it.

| Party | Role in the card | What it gets | What it pays |
| --- | --- | --- | --- |
| Priya (member) | Uses the card for everyday spending and hotel bills | Points on every purchase, and more at the hotel | Her card bill, and any annual fee |
| Northwind Bank (card issuer) | Issues the card, lends the money, runs the account | More spending on its card, and a customer who is less likely to switch | $10 to the program for every 1,000 points |
| Harbourlight Rewards (program) | Creates the points and sells them to the bank | $10 for every 1,000 points sold | $4 per 1,000 points to the hotel when points are used |
| Harbourlight Marina (hotel) | Provides the room | More stays from members who care about points | 5% of the room charge on stays that earn points |

The card follows one simple rule in this guide: 1 point per $1 on everyday spending, and 5 points per $1 at the hotel. The bank pays the same $10 per 1,000 points whichever kind of spending created them.

The bank's data reaches the program in a weekly file, while hotel data arrives daily. That gap causes the timing problem in step 3.

| Idea | Read more |
| --- | --- |
| Why a bank funds points differently from a hotel | [Who funds points](02-who-funds-points.md) |
| What has to be set up to bring a bank on board | [Adding a partner](04-adding-a-partner.md) |

## Why a loyal member prefers the co-branded card

Take a year in Priya's life. She stays five one-night trips at the hotel, $200 each, so $1,000 in room charges. She also spends $6,000 on everyday things such as groceries and fuel.

![Priya's year in points. With a plain card she earns 10,000 points from stays. With the co-branded card she earns 21,000, enough for a free night](../assets/ex-0b-year-with-and-without.svg)

| Points earned in the year | Plain card | Co-branded card |
| --- | --- | --- |
| From the five stays | 10,000 | 10,000 |
| From paying the hotel with the card (5 per $1 on $1,000) | 0 | 5,000 |
| From everyday spending (1 per $1 on $6,000) | 0 | 6,000 |
| Total | 10,000 | 21,000 |
| What it buys | Half a free night | One free night, with 1,000 points left |

A plain card may give her cash back or points of its own, but none of it counts toward the hotel. The co-branded card turns spending she was going to do anyway into progress toward a free night.

For a loyal member the card is attractive for four reasons:

- Everyday spending builds hotel points as well as hotel stays.
- Spending at the hotel earns at a bonus rate.
- A free night arrives in one year instead of two.
- Real cards often add perks such as a yearly free night or faster status. This guide leaves them out to keep the numbers small.

The card is only a good deal if she would actually use the rewards. An annual fee, or a program that makes points worth less, can turn the card into a poor deal.

### The dynamics at work

The card sets up a loop that feeds itself:

1. Priya uses the card for everyday spending and hotel bills.
2. The bank pays the program for the points she earns.
3. Her balance reaches a free night sooner, so she books one.
4. The program pays the hotel for the stay, and the hotel gains a guest who is likely to come back.
5. She keeps using the card, because the next free night is already in sight.

Each party has a reason to keep the loop turning. The program sells points for more than it costs to deliver them. The bank gets spending and loyalty. The hotel gets repeat stays.

Here is the money for Priya's year on the co-branded card, with the free night burned.

| Item | Amount |
| --- | --- |
| Money in from the hotel (5% of $1,000 in room charges) | $50 |
| Money in from the bank (11,000 card points at $10 per 1,000) | $110 |
| Total money in | $160 |
| Money out to the hotel for one free night (20,000 points) | $80 |
| Points still owed to Priya (1,000 points at $4 per 1,000) | $4 |
| Left to run the program | $76 |

Finance watches three things in this loop. Points issued should not run far ahead of points burned, or the liability keeps growing. The price the bank pays per 1,000 points should stay above the cost of delivering them. And the card data has to arrive in time to stop the problem in step 3.

| Idea | Read more |
| --- | --- |
| Funding per 1,000 points against cost per 1,000 points | [Program health metrics](06-program-health-metrics.md) |
| Points as a liability and how it is closed | [The close and controls](05-close-and-controls.md) |
| How the card's timing creates risk | Step 3 below |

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
