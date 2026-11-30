# The processes of loyalty finance

[Back to the README](../README.md) · [Previous: program health metrics](06-program-health-metrics.md) · [Next: implementing a platform](08-implementation.md)

Loyalty finance splits into three components with 15 processes between them. Use this page as a map. It shows what each process does, which systems it touches, what usually goes wrong, and what has to be true when a platform is implemented. Each process can be assessed for gaps in people, process, technology and controls.

## The map

| Component | Process | What it does |
| --- | --- | --- |
| Loyalty ledger | 1. Map loyalty currency to legal currency | Values points in money, including funding of creation and retirement |
| Loyalty ledger | 2. Trace transaction history | Evidences each point from origin to retirement |
| Loyalty ledger | 3. Validate financial rule compliance | Checks calculations against terms and partner agreements |
| Loyalty ledger | 4. Enforce financial data security | Restricts access, storage and manual changes, with a trail back to origin |
| Loyalty ledger | 5. Track liability impact | Models the financial effect of outstanding currency |
| Loyalty ledger | 6. Financial processing | Adjustments, merges, transfers, expirations and control changes |
| Funding and financial integration | 7. Charge out, property owners | Bills hotels for funding based on member activity |
| Funding and financial integration | 8. Charge out, other partners | Bills or reconciles co-brand, airline and other partners |
| Funding and financial integration | 9. Reimbursement, property owners | Pays hotels at folio settlement for redemptions |
| Funding and financial integration | 10. Reimbursement, other partners | Pays or reconciles other partners on redemption |
| Funding and financial integration | 11. Financial system integration | Moves data between loyalty and finance systems, real time, batch or manual |
| Financial analysis and reporting | 12. Financial close and reporting | Monthly and quarterly close, accounting and securities reporting |
| Financial analysis and reporting | 13. Point lifecycle and liability projection | Creation to retirement view, feeding deferred revenue |
| Financial analysis and reporting | 14. Program health and forecasting | Metrics, forecasts and budgets |
| Financial analysis and reporting | 15. Audit and compliance | External and internal audit, fraud mitigation, internal controls |

How they connect: the ledger creates the record, funding turns it into cash flows between partners and properties, and reporting turns both into the accounts and the forecast.

## The systems behind the processes

A loyalty program rarely runs on one system. These are the pieces that appear in almost every design, and the processes below refer to them by name.

| System | Role | Main processes it supports |
| --- | --- | --- |
| Core loyalty platform | Holds member accounts, balances and the earn and burn rules. System of record for member currency | 1, 2, 6 |
| Property systems and night audit feed | Send hotel stay and folio data to the program, usually nightly | 7, 9 |
| Partner feeds and pre-processors | Bring in files from card issuers, airlines and others, and clean them before posting. Often one per partner type | 8, 10 |
| Payment processors and brokers | Carry spend that is paid outside the room bill. Their detail has to be kept for tracing | 2, 7 |
| Event hub | A messaging layer that carries each transaction between systems | 11 |
| Financial layer | A sub-ledger and an accounting rules engine. System of record for the money. Creates journal entries | 1, 3, 5, 12 |
| General ledger | The company's books. Receives journal entries from the financial layer | 12, 15 |
| Reporting repository | One store of financial data that reports and metrics read from | 13, 14 |
| Spreadsheet models | Used for liability, accruals and forecasts when the systems above cannot do it. Each one is a control risk | 5, 12, 14 |
| Ticketing and workflow tools | Used for disputes, close tasks and report requests | 12, 15 |

The two links that matter most are the one between the core loyalty platform and the financial layer, and the one between the financial layer and the general ledger. The first needs its own controls because a mismatch there is the main new risk. See [implementing a platform](08-implementation.md).

## Component 1: the loyalty ledger

The ledger answers "what happened to every point, and what is it worth?"

| Process | Systems involved | Common gap | What to implement |
| --- | --- | --- | --- |
| 1. Map loyalty currency to legal currency | Core loyalty platform, financial layer | The value of a point and the funding source of each point are not stored with the transaction | Record total spend, eligible spend, local currency amount and funding source on every earn. Keep the rate by partner, transaction type and period in configuration |
| 2. Trace transaction history | Core loyalty platform, partner feeds, payment processors | Several tracing methods coexist. Transfers and merges lose origin detail. Posted entries can be edited | Immutable entries. Keep origin, intermediary, every identifier, related transactions, status, partner view and context metadata. See [tracing a point](03-tracing-a-point.md) |
| 3. Validate financial rule compliance | Financial layer rules engine, partner agreements | Calculation logic sits inside many systems, with a different workflow per partner | One rules engine that holds the terms and checks each calculation against them. Rules are data, not code |
| 4. Enforce financial data security | All systems that can write to the ledger | Staff can modify posted transactions. Sources of entries are not restricted | Only authenticated and authorized sources can submit entries. Manual changes are new linked entries with a reason. Access is role based |
| 5. Track liability impact | Financial layer, reporting repository, spreadsheet models | Liability is estimated monthly in a spreadsheet from a lifetime-to-date model | Update liability as activity happens. Keep the redemption-rate estimate as a governed input with an owner |
| 6. Financial processing | Core loyalty platform, financial layer | Adjustments, merges, transfers and expirations are handled by hand and differ by type | Standard handling for each type, each producing linked entries that carry their own journal logic |

Implementation notes for this component:

- Fix the data model first. If eligible spend, funding source and identifiers are not captured at the point of earn, no later system can recover them.
- Limit transaction and token types to a small set so a new rule can be deployed quickly.
- Keep the status of a deferred transaction, such as a free night, in one model from creation to settlement.

## Component 2: funding and financial integration

This component turns the ledger into cash flows and moves the data that makes them possible.

| Process | Systems involved | Common gap | What to implement |
| --- | --- | --- | --- |
| 7. Charge out, property owners | Property systems, night audit feed, financial layer | Funding is seen only on the monthly invoice. Spend capture is incomplete, and foreign-currency detail is often missing | Calculate the charge per stay from eligible spend and the configured rate. Show it per stay, and roll it into the invoice |
| 8. Charge out, other partners | Partner feeds, pre-processors, financial layer | Each partner type has its own invoice preparation. Files arrive in batches under varying terms | One standard validation for inbound files. Timing set per partner. A partner portal to post invoices and exchange charge-out information |
| 9. Reimbursement, property owners | Property systems, folio settlement, financial layer | Reimbursement is worked out late and checked by hand | Calculate at folio settlement using the configured rate. Handle cancellations and disputes through a tracked status |
| 10. Reimbursement, other partners | Partner feeds, financial layer | Payments to and from partners are executed and tracked by hand | Same configuration as other partners, with automated matching of invoices to payments |
| 11. Financial system integration | Event hub, core loyalty platform, financial layer, general ledger | Data moves by a mix of real-time feeds, batch files and manual steps, with no controls over the sync | Event hub with preventive and detective controls. A deliberate timing choice per feed. Journal entries validated before posting |

Implementation notes for this component:

- A new partner should need configuration, not code. Test this by adding a dummy partner during the proof of concept.
- Charge out and reimbursement logic is loyalty specific, so even the best-fit finance product usually needs custom work here. Plan for it.
- Choose near real time where a late event creates a wrong balance or a manual accrual, and keep slow, low-value flows on a schedule. See [the near-real-time table](08-implementation.md).
- Set up a dispute queue that sorts by type and routes urgent items. More lines per partner means more disputes, so the queue is part of the design, not an afterthought.

See [who funds points](02-who-funds-points.md) and [adding a partner](04-adding-a-partner.md) for the concepts behind these five processes.

## Component 3: financial analysis and reporting

This component answers "are the books right, and is the program healthy?"

| Process | Systems involved | Common gap | What to implement |
| --- | --- | --- | --- |
| 12. Financial close and reporting | Financial layer, general ledger, spreadsheet models | Close tasks tracked in an offline file. Many manual journal entries. Reports need an IT ticket | Automated journal feeds with validation. A close checklist inside the workflow tool. Self-service reporting |
| 13. Point lifecycle and liability projection | Financial layer, reporting repository | Lifecycle and liability are modelled apart from the ledger | One lifecycle view from creation to retirement, feeding deferred revenue and the short-term and long-term split |
| 14. Program health and forecasting | Reporting repository, spreadsheet models | Two forecast models for the same partner, one for accounting and one for operations, give different numbers | One source of truth. One definition and one owner for each headline metric. See [program health metrics](06-program-health-metrics.md) |
| 15. Audit and compliance | All systems, ticketing tools | Traceability to origin is manual and slow. Controls work but lean on people | Controls designed into the process, with automated tie-out between loyalty and finance systems. Audit requests answered from the system |

Implementation notes for this component:

- Redesign the controls with the new process, and agree them before go live. Auditors will ask for them on day one.
- Convert historical data. Liability and redemption analysis need the past.
- Reuse reporting and analytical tools the company already owns where it can, so the new repository adds no extra tool for finance to learn.
- See [the close and controls](05-close-and-controls.md) for the manual journal entries that most often remain after go live.

## From process gaps to implementation

The process view feeds the implementation path directly.

| Step | Use of this page | Read more |
| --- | --- | --- |
| Assess gaps | Walk the 15 processes and note what is manual, inconsistent or missing in people, process, technology and controls | [Implementing a platform](08-implementation.md) |
| Define capabilities | Turn each gap into a capability, such as "charge-out rates configurable by partner", and rate its maturity and priority | [Implementing a platform](08-implementation.md) |
| Choose buy or build | Check each option against the capabilities for the processes you rated highest | [Implementing a platform](08-implementation.md) |
| Prove it | Test one flow end to end, for example one partner through charge out, with the sync controls in place | [Implementing a platform](08-implementation.md) |
| Check readiness | Use the diagnostic checklist by process group | [Diagnostic checklist](09-diagnostic-checklist.md) |

A practical order for a first release is to fix the ledger data model (component 1), then the funding flows and the sync (component 2), then close and reporting (component 3). Controls are designed alongside each, not at the end.

## Where each process appears in the example

| Process | Example step | Concept page |
| --- | --- | --- |
| 7 and 8. Charge out | [Step 1](01-the-example.md#step-1-the-stay-earns-points), [Step 2](01-the-example.md#step-2-the-card-earns-points) | [Who funds points](02-who-funds-points.md) |
| 2 and 6. Trace transaction history, financial processing | [Step 3](01-the-example.md#step-3-the-refund-and-the-booking-cross) | [Tracing a point](03-tracing-a-point.md) |
| 11. Financial system integration | [Step 3](01-the-example.md#step-3-the-refund-and-the-booking-cross) | [Implementing a platform](08-implementation.md) |
| 9 and 10. Reimbursement | [Step 4](01-the-example.md#step-4-the-free-night-is-stayed-and-paid) | This page |
| 5, 12 and 13. Liability, close and lifecycle | [Step 5](01-the-example.md#step-5-finance-sees-the-whole-picture) | [The close and controls](05-close-and-controls.md) |
| 14. Program health | [Step 5](01-the-example.md#step-5-finance-sees-the-whole-picture) | [Program health metrics](06-program-health-metrics.md) |
| Earn and burn, co-branded card | [First sections of the example](01-the-example.md#first-how-a-loyalty-program-earns-and-burns) | [Who funds points](02-who-funds-points.md) |
