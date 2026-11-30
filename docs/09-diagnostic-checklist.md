# Diagnostic checklist for any loyalty program

[Back to the README](../README.md) · [Previous: implementing a platform](08-implementation.md) · [Next: glossary](10-glossary.md)

Use these to size up a program in a first conversation with its finance lead. Each group links to the page that explains it.

## Funding ([who funds points](02-who-funds-points.md))

- [ ] Every point can be linked to a funding source and an invoice.
- [ ] Eligible spend and local currency are captured on each transaction.
- [ ] Charge-out rates are configurable by partner, transaction type and period.

## Ledger and traceability ([tracing a point](03-tracing-a-point.md))

- [ ] Entries cannot be edited or deleted once written.
- [ ] Transfers and account merges keep their origin detail.
- [ ] One status model runs from creation to settlement.

## Partners ([adding a partner](04-adding-a-partner.md))

- [ ] A new partner needs configuration, not code.
- [ ] Inbound files pass one standard validation.
- [ ] Disputes go through a tracked queue.
- [ ] There is a rule for a reversal that exceeds the member's balance.

## Close and controls ([the close and controls](05-close-and-controls.md))

- [ ] The number of manual journal entries and offline reconciliations is known.
- [ ] Journal feeds are validated before posting.
- [ ] The sync between loyalty and finance systems has its own controls.
- [ ] Audit requests for transaction history are answered from the system, not rebuilt by hand.

## Liability and metrics ([program health metrics](06-program-health-metrics.md))

- [ ] The redemption-rate estimate has a named owner and an update schedule.
- [ ] Liability can be estimated close to real time, without waiting for a lifetime-to-date model.
- [ ] Each headline metric has one definition and one calculation owner.
- [ ] Finance can run its own reports without raising a ticket.

## Platform ([implementing a platform](08-implementation.md))

- [ ] The core loyalty platform and the financial layer each have a clear system-of-record role.
- [ ] Control changes are scheduled before go live.
- [ ] Each feed has a deliberate timing choice, batch or near real time.
