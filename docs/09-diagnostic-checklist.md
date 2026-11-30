# Diagnostic checklist for any loyalty program

[Back to the README](../README.md) · [Previous](08-capability-and-vendor-findings.md) · [Next: limits and sources](10-limits-and-sources.md)

Use these to size up a program in a first conversation with its finance lead.

## Funding

- [ ] Every point can be linked to a funding source and an invoice.
- [ ] Eligible spend and local currency are captured on each transaction.
- [ ] Charge-out rates are configurable by partner, transaction type and period.

## Ledger and traceability

- [ ] Entries cannot be edited or deleted once written.
- [ ] Transfers and account merges keep their origin detail.
- [ ] One status model runs from creation to settlement.

## Partners

- [ ] A new partner needs configuration, not code.
- [ ] Inbound files pass one standard validation.
- [ ] Disputes go through a tracked queue.

## Close and controls

- [ ] The number of manual journal entries and offline reconciliations is known.
- [ ] Journal feeds are validated before posting.
- [ ] The sync between loyalty and finance systems has its own controls.
- [ ] Audit requests for transaction history are answered from the system, not rebuilt by hand.

## Liability and metrics

- [ ] The redemption-rate estimate has a named owner and an update schedule.
- [ ] Liability can be estimated close to real time, without waiting for a lifetime-to-date model.
- [ ] Each headline metric has one definition and one calculation owner.
- [ ] Finance can run its own reports without raising a ticket.
