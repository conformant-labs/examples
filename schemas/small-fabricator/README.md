# Steel coating operations

Customers, coating jobs, production stages, quality checks and dispatch for a steel coating business.

[`schema.plato`](schema.plato): 19 models, 128 actions, 10 views, 8 roles.

## Roles

- `OfficeAdmin`: Maintains customers, leads, collection plans and feedback.
- `Estimator`: Prepares and issues job quotes.
- `ProductionManager`: Schedules jobs and coordinates factory production.
- `Operator`: Acknowledges briefings and records production evidence, without pricing or QA sign-off.
- `QualityInspector`: Inspects work and signs off quality and defect closure.
- `Accounts`: Approves credit accounts, invoices work and records payments.
- `Integration`: Updates ServiceM8 and Xero synchronization state only.
- `Auditor`: Reads operations and accounts without changing them.

## Models

- `User`
- `Customer`
- `Contact`
- `Lead`
- `Job`: The authoritative high-level workflow state for a ServiceM8-linked job. Related briefings, process steps, inspections, handovers, and feedback requests are evidence for a named person to review before confirming each milestone.
- `ServiceM8JobSync`: How a job stands with ServiceM8: the integration's own record of the link, which the Integration role reads whole and keeps in step.
- `JobItem`
- `Quote`
- `QuoteLine`
- `CrewBriefing`: Evidence that an assigned operator received and understood the job brief.
- `JobProcessStep`: Signed production evidence reviewed before confirming work completion on the job.
- `QualityInspection`: Named QA evidence reviewed before confirming quality approval on the job.
- `Defect`
- `Invoice`
- `XeroInvoiceSync`: How an invoice stands with Xero: the integration's own record of the link, which the Integration role reads whole and keeps in step.
- `Payment`
- `Handover`: Payment, release, and collection evidence reviewed before confirming job handover.
- `FeedbackRequest`: Review, testimonial, or referral evidence reviewed before closing the customer journey.
- `Referral`

## Views

- `QuotesQueue`
- `FactorySchedule`
- `ProductionCalendar`: Scheduled jobs as bars from their scheduled start to their scheduled finish. The dates are set as a job is scheduled (`confirmJobScheduled`, from "Quote Issued" only), so the calendar reads the factory's schedule: a drag of a job already scheduled is refused.
- `AwaitingQualityApproval`
- `ReadyToInvoice`
- `AwaitingCollection`
- `FeedbackFollowUp`
- `UnpaidInvoices`
- `FailedInvoiceSync`
- `FailedJobSync`
