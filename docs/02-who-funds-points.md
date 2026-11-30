# Who funds points, and how is it tied to member spend?

[Back to the README](../README.md) · [Previous: the example](01-the-example.md) · [Next: tracing a point](03-tracing-a-point.md)

Partners fund points, and the amount should follow eligible member spend. Every point is a promise to deliver value later, so someone has to pay for it.

![The money loop: funding partners pay in through charge out, redemption hosts are paid through reimbursement, and the ledger records both and posts to the general ledger](../assets/money-loop.svg)

## Who pays

- Hotel owners. In a hotel program, the owner of each property usually pays the program a share of the spend that earns points at that property. This holds whether the hotel is franchised, managed or owned, although the finance systems downstream differ by type.
- Co-brand card partners. A bank usually buys points at an agreed price per point, so its funding is volume times price rather than a share of spend.
- Other partners. Airlines, car rental, restaurants and ride-sharing partners pay under their contracts. Either the program bills them, or they pay first and the program reconciles afterwards.
- The program itself. Elite bonuses, promotions and goodwill points often have no external funder, so their cost sits with the program.

## How funding follows spend

- Record eligible spend and the local currency amount on every transaction.
- Record the funding source of every point created.
- Set rates by partner, transaction type and time period.
- Choose timing per partner: monthly invoice, scheduled run or per transaction.
- Keep one status for each charge, from creation to settlement.

## Where programs usually fall short

- Spend capture is incomplete for some partners, and foreign-currency detail is missing.
- Calculation logic sits inside many systems, with a variant per partner.
- Timing differs by partner type, which makes cash forecasting harder.

## Question to ask

For any point in circulation, can you name who paid for it, how much, and on which invoice?

## See it in the example

[Step 1](01-the-example.md#step-1-the-stay-earns-points) shows a hotel funding a stay. [Step 2](01-the-example.md#step-2-the-card-earns-points) shows a bank funding card spend at a different price.
