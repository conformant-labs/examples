# Conformant example schemas

[Conformant](https://conformant.com) runs a business on its own schema: the
records it keeps, who may read them, and the actions that change them, written
in one file in Conformant's schema language (`.plato`).

These are complete, working schemas to read, copy and adapt, whether you are a
person setting up a workspace or an assistant helping one.

<!-- examples -->
| Example | What it models | Size |
| --- | --- | --- |
| [Software team issues](schemas/software-company/) | Issues and projects for a small software team. The smallest example: start here. | 2 models, 5 actions, 0 views, 1 role |
| [Construction progress billing](schemas/progress/) | Contracts, progress claims, payment schedules and variations for a commercial subcontractor. | 24 models, 71 actions, 10 views, 9 roles |
| [Head contractor variations](schemas/variations/) | Client instructions, competing trade quotes and variation submissions for a head contractor, with a portal view for subcontractors. | 8 models, 31 actions, 9 views, 4 roles |
| [Steel coating operations](schemas/small-fabricator/) | Customers, coating jobs, production stages, quality checks and dispatch for a steel coating business. | 19 models, 128 actions, 10 views, 8 roles |
| [Residential builder operations](schemas/small-residential-builder/) | Projects, trades, procurement, scheduling, defects and client handover for a principal contractor. | 25 models, 47 actions, 23 views, 6 roles |
| [Townhouse development and construction](schemas/design-build-developer/) | Feasibility, procurement, supplier claims, purchaser updates and rectification review for a developer that builds its own projects. | 31 models, 86 actions, 35 views, 10 roles |
<!-- /examples -->

Each folder under [`schemas/`](schemas/) holds the schema and a README listing
its roles, models and views.

## Using an example

1. Open your workspace's **Schema** page and choose **Edit**.
2. Paste the example's `schema.plato` over what is there.
3. Choose **Review changes**, check what it would change, and save.

An Admin's save takes effect at once; anyone else's becomes a change request
for an Admin to review. Lines starting with `#` are notes for readers and are
dropped on save; `"""descriptions"""` are kept.

Pasting replaces the whole schema, so use an example whole in a new workspace.
In a workspace that already has records, copy across the models you want
instead.

## For assistants

An assistant connected to a workspace
([how to connect one](https://conformant.com/docs/assistants)) reads and
changes its schema with the workspace's own tools. Use these files as worked
examples of the language:

- Start with [`software-company`](schemas/software-company/schema.plato): two
  models,
  one role, a lifecycle and its actions.
- Model the business's own records and words, not these. An example shows how
  to write a lifecycle, a read rule or a view; it is not a template for
  someone else's business.
- Records change only through a model's actions, each naming the roles that
  may run it (`by`). Give every state change its own action.
- Do not declare `id`, `createdAt`, `updatedAt` or `sortOrder`: every model
  has them already.
- Views are queries: see the
  [query reference](https://conformant.com/docs/query).

## Keeping these current

The schemas are exported from Conformant's own repository, where each is
checked against the current language on every change. Report a problem with an
example by opening an issue here.
