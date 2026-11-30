# Implementing a loyalty finance platform, and why it is desired

[Back to the README](../README.md) · [Previous: the processes](07-processes.md) · [Next: diagnostic checklist](09-diagnostic-checklist.md)

A loyalty finance platform is a dedicated financial layer that sits beside the core loyalty platform. It records the money side of every loyalty transaction, creates journal entries automatically, and gives finance one place to reconcile, close and report.

## Why it is desired

Core loyalty platforms are built to hold member balances and apply earn and burn rules. They are not built to do accounting. As a program grows, the gap shows up as manual work and audit risk.

| Problem in a growing program | What a financial layer gives | Why it matters |
| --- | --- | --- |
| Reconciliation is manual and slow | Automated matching between loyalty, partner and finance records | Fewer errors and a faster close |
| Each partner has its own logic | Configurable rates, timing and validation per partner | New partners go live without custom code |
| Tracing a point takes days | One ledger with linked, immutable entries | Audits and disputes are answered from the system |
| Journal entries are keyed by hand | A rules engine that creates entries and posts them to the general ledger | Less risk of misstatement |
| Liability is estimated monthly in spreadsheets | Liability updated as transactions occur | Better forecasts and earlier warning |
| Finance waits on IT for reports | Self-service reporting on one repository | Faster answers, fewer tickets |
| Systems struggle at higher volume | A cloud-based platform built for large transaction volumes | The program can grow without a rebuild |

## The target shape: two systems of record

![Two systems of record: the core loyalty platform holds member balances and the financial layer holds the money, joined by an event hub with controls, feeding the general ledger and a reporting repository](../assets/two-systems.svg)

- The core loyalty platform stays the system of record for member balances, accounts and benefit rules.
- The financial layer is the system of record for financial transactions. It holds a sub-ledger, a rules engine and the funding and reimbursement logic.
- An event hub carries every transaction from one to the other. The synchronization needs preventive and detective controls, because a mismatch between the two is the main new risk.
- Analytics and reporting read from one financial repository, so the metrics agree.

## Step 1: work out what you need with a capability analysis

Start from the gaps in each process, turn them into capabilities, and rate each one.

1. For each of the [15 processes](07-processes.md), list what is manual, inconsistent or missing.
2. Turn each gap into a capability, for example "charge-out rates configurable by partner".
3. Rate current maturity on a four-point scale: adequate as is, some enhancement, significant enhancement, or new.
4. Rate priority as immediate, mid-term or longer term.
5. Tag each capability to a guiding principle so the list can be sorted by purpose. Useful principles are controls and transparency, process automation, a technology strategy that scales, analytics and reporting, migrated history, and stakeholder buy-in.

Why this is desired: it turns opinions into a ranked list, shows how big the change is, and gives vendors and the build team the same requirements. It also stops you from buying features you do not need.

How to read the result: a list that is mostly new or heavily enhanced, and mostly immediate, points to a large program that needs phasing. A principle with many capabilities shows what the platform is really for. Do not assume it is automation. In many programs it is controls and traceability.

## Step 2: decide to buy or build

Compare the options on the same attributes:

| Attribute | What to ask |
| --- | --- |
| Capability | Does it cover the required capabilities? |
| Scalability | Can it keep working as the program grows? |
| Consistency and performance | Will the vendor deliver quality for the life of the contract? |
| Product investment | Is the vendor investing in the product? |
| Customization required | How much work is needed to fit our systems? |
| Cost | License, implementation and maintenance |
| Timeline | How long to go live? |
| Support | Implementation help, training and administration |

Typical options are an enterprise accounting hub from a large software vendor, a specialist sub-ledger product, an ERP-native finance consolidation tool, and a custom build. Points to expect:

- Every option needs integration work. Loyalty-specific logic such as charge out and reimbursement often needs custom development even in the best-fit product.
- A custom build is a large effort with scalability risk.
- A product that is not cloud-based can conflict with a cloud-first strategy.
- Larger vendors cost more and usually offer more flexibility.
- A distributed ledger (blockchain) is sometimes proposed as a custom ledger. It has limited adoption in large loyalty programs, needs scarce skills, and would still need automation to post to the general ledger, so it is rarely the first choice.

Decide the core loyalty platform first, or at least in parallel. The financial layer has to sync with it, so its capabilities and data model constrain what you can choose.

## Step 3: implement in stages

![Six steps from a gap assessment to a stable platform: assess gaps, define capabilities, choose buy or build, proof of concept, build in phases, go live and stabilize](../assets/implementation-roadmap.svg)

| Stage | What happens | Why it is desired |
| --- | --- | --- |
| Assess gaps | Walk the processes and list manual steps and control gaps | Everything else builds on an honest baseline |
| Define capabilities | Rate maturity and priority | A ranked list guides scope and sequence |
| Choose buy or build | Score options on the attributes above | Avoids picking on brand or price alone |
| Proof of concept | Test one flow end to end, often about eight weeks | Finds integration and data problems cheaply, before the contract is signed or the build is funded |
| Build in phases | Repeat plan and design, sprint, integrate, test and deploy, optimize | Delivers value early and limits big-bang risk |
| Formalize control changes | Redesign controls with the new process, before go live | Auditors expect them from day one |
| Convert history | Migrate historical data | Liability and redemption analysis need the past |
| Test and go live | Integration and user acceptance testing, then cutover | Proves the flows with real scenarios |
| Stabilize and train | Support, knowledge transfer and change management | Teams stop relying on the old spreadsheets |

A full implementation commonly takes a year or more. Sequence it with other platform programs so integration work is not repeated.

## Cost drivers

Investment costs: software licenses, annual maintenance, extra storage, integrations with upstream and downstream systems, and complex business and accounting rules.

Organizational costs: program management, transition from legacy systems, process redesign, control redesign and user training. The second group is the one teams most often underestimate.

## Near real time: when it is worth it

Moving from batch to near-real-time data helps most where timing creates manual work: accruals, reversals and reconciliation.

| Topic | Batch | Near real time | New risk to manage |
| --- | --- | --- | --- |
| Points posting | Posted a day or more after the event | Posted within minutes | Duplicate or out-of-order events |
| Month end | Manual accrual for unprocessed activity | Activity recorded when it happens | Cut-off rules still needed for late events |
| Card refund | Reversal lands after the booking | Reversal posts first, booking checks the balance | A reversal can arrive before its original earn |
| Hotel funding view | Seen on the monthly invoice | Seen per stay as it happens | More lines to dispute, so a queue is needed |
| Liability | Estimated at month end by a model | Updated as activity completes | Quality still depends on the redemption rate |
| Reconciliation | Matched by hand after the invoice cycle | Matched continuously | Needs one status from creation to settlement |

Near real time means events post within minutes. It does not mean every system answers in milliseconds. Speed up the flows where a late event leads to a wrong balance or a manual accrual, and leave low-value, slow-moving flows on a schedule.

## Common mistakes

- Treating the project as an automation project when the real need is control and traceability.
- Choosing the finance product before the core loyalty platform.
- Leaving control redesign until after go live.
- Skipping the proof of concept.
- Underestimating training and change management.
- Moving every feed to real time at once.

## Question to ask

Which capabilities, if missing at go live, would force finance back to spreadsheets? Those are your must-haves.

## See it in the example

[Step 3](01-the-example.md#step-3-the-refund-and-the-booking-cross) is the batch versus near-real-time trade-off in miniature.
