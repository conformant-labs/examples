# Construction progress billing

Contracts, progress claims, payment schedules and variations for a commercial subcontractor.

[`schema.plato`](schema.plato): 24 models, 71 actions, 10 views, 9 roles.

## Roles

- `OfficeAdmin`: Maintains counterparty and contract contact details without commercial approval authority.
- `QuantitySurveyor`: Prepares items, draft claims and variation pricing without sending or approval authority.
- `Accounts`: Sends billing documents and prepares payment schedules.
- `SiteWorker`: Records site issues without changing claim amounts or approvals.
- `Auditor`: Reads the billing register without changing it.
- `Admin`: The workspace's built-in role for its administrators, re-declared so the schema can name it: they run the built-in record edits and the setup actions naming them.
- `Manager`: Roles do not inherit, so a manager who also keys in claims holds both Manager and Member.
- `Member`
- `XeroSyncRole`

## Models

- `Record`: Records change only through the actions each model declares: the built-in create, update and delete are the administrators'.
- `User`
- `Address`
- `XeroConnection`
- `TaxRate`
- `Business`
- `BusinessSelf`
- `Contract`: A construction contract between two parties
- `ContractPortal`: What a claimant sees of a contract they claim against: its site, start, scope and documents.
- `ContractContact`
- `SalesContract`
- `PurchaseContract`
- `Item`
- `Claim`: A progress claim (invoice) against a contract
- `ClaimXero`
- `ClaimPortal`: What a claimant sees of a claim on their contract: its number, dates and the documents behind it, not its working notes or totals.
- `Schedule`: A payment schedule (response to a claim, adjusting amounts)
- `ScheduleNote`
- `Line`: A line item on a claim, representing a billable amount: one per item.
- `ScheduleLine`: A line in a payment schedule (an adjustment to a claim). Its claim is its schedule's, and it is not a Line: a claim keeps one Line per item, which its schedule's lines adjust.
- `Issue`
- `Variation`: A contract variation (change order) linked to an issue
- `VariationLine`
- `VariationApproval`

## Views

- `Active`
- `Archived`
- `Draft`
- `Sent`
- `PaymentsDue`: Claims on the day each falls due. A draft moves by drag, through `updateClaimDraft`; once a claim is sent or scheduled its due date is fixed, and a drag is refused.
- `Voided`
- `DraftSchedules`
- `SentSchedules`
- `Progress`
- `ClaimPeriods`
