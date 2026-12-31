# Townhouse development and construction

Feasibility, procurement, supplier claims, purchaser updates and rectification review for a developer that builds its own projects.

[`schema.plato`](schema.plato): 31 models, 86 actions, 35 views, 10 roles.

## Roles

- `OfficeAdmin`: Maintains the staff, company and contact directories.
- `DevelopmentManager`: Controls acquisition, feasibility, development setup and appointments.
- `QuantitySurveyor`: Manages trade procurement, subcontracts, variations and claim assessments.
- `SiteManager`: Coordinates programme, site records, inspections and defect closure.
- `SalesConsultant`: Maintains buyers, sales and purchaser communication.
- `Accounts`: Records supplier payments and settlement completion.
- `Auditor`: Reads the development portfolio without changing it.
- `CommercialApprover`: Authorises variation decisions and trade-package awards. Grant separately from job titles.
- `DeliveryReviewer`: Verifies RFI responses and completed rectification before closure.
- `CommunicationsReviewer`: Approves purchaser communications. Sending is recorded separately; no email is sent by an action.

## Models

- `Staff`
- `Company`
- `Contact`
- `SiteOpportunity`
- `Feasibility`
- `Development`
- `DevelopmentFinance`: A development's budget and forecasts: the development manager's, kept apart from the record everyone on site reads.
- `DevelopmentStage`
- `Unit`
- `ConsultantAppointment`
- `CostCode`: One portfolio-wide cost code list, so the same work is coded the same way on every development.
- `TradePackage`: Procurement scope, saved recommendation and award decision; forecasts remain editable during delivery.
- `Subcontract`
- `SubcontractPortal`: What a subcontractor sees of their subcontract: its number, status, value and dates.
- `ProgrammeMilestone`
- `RFI`: Design question and saved consultant response; delivery review closes the record.
- `SiteInstruction`
- `Variation`: Suggested commercial change; amounts are fixed when submitted for a decision.
- `SubcontractItem`: Reusable subcontract schedule items, matching the payments schema's Item model.
- `SupplierClaim`
- `SupplierClaimPortal`: What a subcontractor sees of a claim on their subcontract: what they claimed and what was assessed, retained and paid, with the documents behind it.
- `SupplierClaimLine`: A current-period claim row linked to a subcontract item, with separate internal assessment.
- `QualityInspection`
- `Defect`: Inspection finding with trade rectification evidence and delivery verification.
- `Buyer`
- `Sale`
- `SalePortal`: What a buyer sees of their purchase: the home it is.
- `BuyerUpdate`: Purchaser communication drafted from delivery records, reviewed, then recorded as sent externally.
- `BuyerUpdatePortal`: What a buyer sees of an update sent to them: the period, progress, what settlement needs and what comes next.
- `PreSettlementInspection`
- `Settlement`

## Views

- `Pipeline`
- `AcquiredSites`
- `Consenting`
- `OnSite`
- `Settling`
- `Unsold`
- `UnderContract`
- `UpcomingSettlements`
- `SettlementCalendar`: Settlements still to come, each on the day it is forecast. Dragging one to another day sets its forecast date through `updateSettlement`.
- `ClaimsOutstanding`
- `OpenDefects`
- `OverBudgetPackages`
- `PackagesToAward`
- `OpenRFIs`
- `BuildRates`
- `PendingVariations`
- `ClaimsToAssess`
- `DisputedClaims`
- `AnsweredRFIs`
- `TenderingPackages`
- `PackagesAwaitingAward`
- `DraftBuyerUpdates`
- `BuyerUpdatesAwaitingReview`
- `ApprovedBuyerUpdates`
- `DelayedStages`
- `ActiveStages`
- `StageCalendar`: Each development stage as a bar from its planned start to its planned finish. Dragging a bar moves both dates by the same days, through `updateDevelopmentStage`.
- `ScheduledInspections`
- `InspectionsNeedingAttention`
- `UnassignedDefects`
- `InProgressDefects`
- `ReviewDefects`
- `StageProgramme`
- `TradeProgramme`
- `MilestoneForecast`
