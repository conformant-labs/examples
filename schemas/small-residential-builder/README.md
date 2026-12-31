# Residential builder operations

Projects, trades, procurement, scheduling, defects and client handover for a principal contractor.

[`schema.plato`](schema.plato): 25 models, 47 actions, 23 views, 6 roles.

## Roles

- `OfficeAdmin`: Maintains the staff, company and contact directories.
- `ProjectManager`: Controls project setup, coordination and client communication.
- `QuantitySurveyor`: Manages estimates, cost codes, procurement, variations and claim assessments.
- `SiteManager`: Coordinates programme, site instructions, safety, inspections and defect closure.
- `Worker`: Records daily site activity and rectification progress without commercial or inspection authority.
- `Auditor`: Reads project and commercial records without changing them.

## Models

- `User`
- `Company`
- `Contact`
- `Opportunity`
- `Estimate`
- `Project`
- `ProjectCommercial`: What a project is worth: the contract and its approved variations, for the project manager and the QS, not the site.
- `ProjectContact`
- `ProgrammeStage`
- `CostCode`
- `Subcontract`
- `SubcontractPortal`: What a subcontractor sees of their subcontract: its number, status, value and dates.
- `PurchaseOrder`
- `RFI`
- `SiteInstruction`
- `Variation`
- `ProgressClaim`
- `SupplierClaim`
- `SupplierClaimPortal`: What a subcontractor sees of a claim on their subcontract: what they claimed, what was approved, retained and paid.
- `DailyLog`
- `SafetyRecord`
- `QualityInspection`
- `Defect`
- `ClientUpdate`
- `ClientUpdatePortal`: What a client sees of a published update on their project.

## Views

- `Onsite`
- `Preconstruction`
- `DefectsLiability`
- `OpenRFIs`
- `AwaitingPayment`
- `SubcontractorPayables`
- `OpenDefects`
- `DefectCalendar`: Open defects on the day each is due. Dragging one to another day sets its due date through `updateDefect`; one without a due date waits in the "Undated" tray.
- `EstimatingPipeline`
- `SubmittedEstimates`
- `OutstandingPurchaseOrders`
- `DeliveryCalendar`: Purchase orders still to arrive, each on the day it is required on site. Dragging one to another day sets its required date through `updatePurchaseOrder`.
- `DelayedStages`
- `StageCalendar`: Each programme stage as a bar from its planned start to its planned finish. Dragging a bar moves both dates by the same days, through `updateProgrammeStage`.
- `ClaimsInPreparation`
- `ClaimsAwaitingAssessment`
- `DisputedClaims`
- `SupplierClaimsToAssess`
- `DisputedSupplierClaims`
- `SiteWeek`: This week's site diaries: each project on site against each day of the week, the crew on site in each day's log. A project with a log this week is listed even after it leaves construction.
- `Programme`
- `Schedule`
- `ProjectSchedule`
