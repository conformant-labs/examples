# Head contractor variations

Client instructions, competing trade quotes and variation submissions for a head contractor, with a portal view for subcontractors.

[`schema.plato`](schema.plato): 8 models, 31 actions, 9 views, 4 roles.

## Roles

- `OfficeAdmin`: Maintains project and subcontractor contact details.
- `QuantitySurveyor`: Prepares instructions, competing prices and draft submissions.
- `CommercialManager`: Signs off client submissions and resolves commercial outcomes.
- `Auditor`: Reads the variation register without changing it.

## Models

- `Project`
- `Subcontractor`
- `ClientInstruction`
- `Variation`: One independently priced scope of a client instruction, with competing subcontractor requests. Pricing and client review can proceed concurrently.
- `PricingRequest`
- `PricingRequestPortal`: What a subcontractor sees of a pricing request sent to them: what is asked, by when, and the quote they gave.
- `Submission`: One submission version with a frozen snapshot of the selected subcontractor quote and its latest client response.
- `SubmissionPortal`: What a client reviewer sees of a submission put to them: the issued total and the letter, never the cost, margin or quote behind it.

## Views

- `OpenVariations`
- `AwaitingQuotes`
- `QuotesDue`: Pricing requests not yet answered, each on the day its quote is due. A draft moves by drag, through `updateRequestDraft`; once a request is sent its due date is fixed, and a drag is refused.
- `AwaitingClientResponse`
- `QuotesForReview`
- `OpenInstructions`
- `DraftSubmissions`
- `ChangesRequested`
- `PartiallyApproved`
