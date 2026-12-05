# Data design and cancellation definition

## Implementation status

The customer and customer_month tables were implemented during Sprint 2.
The retention_action table and action workflow were implemented during
Sprint 4.

No customer tables were created during Sprint 1. The original proposal
provided the starting point for the later implementation.

This document describes the delivered model. Historical verification
results remain in the corresponding sprint and task reports.

Schema source: backend/app/schema.py.

## Synthetic data and cohort assumptions

All customer observations are synthetic.
They are not real IVI customer records.

Each monthly observation represents one customer in one calendar month.

The cohort is assumed to contain customers with an active subscription
at the beginning of that month. Customers joining during the month are
excluded from that month's cohort.

Customers who request cancellation during the month remain in the
starting cohort and its denominator.

Assume at most one active subscription per customer at a time.

Cohort eligibility and cross-month subscription history are dataset
assumptions, not facts independently verified by the application.

## Observation window

The conceptual observation window uses UTC calendar-month boundaries:
the month start is included and the next month start is excluded.

For October 2026:

2026-10-01 00:00:00 UTC <= event time < 2026-11-01 00:00:00 UTC.

The database stores monthly aggregates, not individual event timestamps.
The first day identifies the observation month; it does not mean that
all activity occurred on that day.

A final monthly rate requires a fully observed month. The application
does not independently verify month completeness.

Selecting the latest available month is a display default, not proof
that its observation period is complete.

## Cancellation-request definition

cancelled_in_month is true when a customer in the starting cohort
submits at least one subscription cancellation request during the month.

This measures cancellation requests, not necessarily the end of paid
access. A request counts in the month it is submitted even if access
ends later.

Repeated requests by one customer in one month count once.
A later withdrawal does not erase the request from this metric.

Payment failures and low viewing activity alone do not count as
cancellation requests. Automatic termination for non-payment is outside
this operational definition.

Missing cancellation information must not be interpreted as false.
Required missing values are rejected by CSV validation.

## Entities and relationships

### Customer

The customer table stores one identity per fictional subscriber.

| Field | Storage | Meaning |
| --- | --- | --- |
| customer_id | Text, primary key | Stable synthetic customer identifier |

The database rejects an empty identifier or one containing only ordinary
spaces. The CSV validator additionally enforces the canonical synthetic
identifier format.

No names, email addresses or other personal identifiers are required.

### Customer month

The customer_month table stores monthly observations.

Its composite primary key is:
(customer_id, observation_month).

customer_id references customer.customer_id.
One customer may have multiple observations in different months.
The same customer-month pair cannot occur twice in the table.

All fields are required.

| Field | Storage | Definition and rule |
| --- | --- | --- |
| customer_id | Text, foreign key and part of primary key | Synthetic customer identity |
| observation_month | Date, part of primary key | First day of the observed month |
| plan | Text | Beginning-of-month plan: Basic, Standard or Premium |
| tenure_months | Integer | Completed months since the current subscription period began, measured at month start; non-negative |
| viewing_hours | Numeric | Total viewing hours during the month; finite and non-negative |
| payment_failures | Integer | Failed payment attempts during the month; non-negative |
| support_requests | Integer | Distinct support tickets opened during the month; non-negative |
| cancelled_in_month | Boolean | Whether at least one cancellation request occurred under the definition above |

The plan categories are fictional project assumptions, not verified
IVI subscription plans.

A mid-month plan change does not change the recorded starting plan.

Monthly activity totals cover the observation window, including activity
after a cancellation request when access remains active.

The database enforces required values, valid plans, first-day dates,
non-negative numeric values, and primary/foreign keys.
NaN and positive or negative Infinity are rejected for viewing_hours.

Numeric viewing values are stored without forcing two decimal places.
Display rounding does not redefine the stored observations.

## Import validation and duplicate handling

The CLI validates the complete CSV file before database writes.

Repeated customer-month pairs within one CSV file cause whole-file
validation failure.

For a valid file:

- A new customer-month pair is inserted.
- An existing pair with identical validated values is unchanged.
- An existing pair with different values causes a conflict and rolls
  back the entire import.

Missing customer identities are created within the same transaction.

Existing observations are not silently overwritten.
An import for one month does not change another month's identity.

CSV validation and database constraints provide complementary checks.
Database storage limits also apply.

See:
- [CSV validation](csv-validation.md)
- [PostgreSQL import history and constraints](postgresql-import.md)
- [Current setup and import instructions](setup.md)

## Indicator definitions

### Cohort size

The number of customer-month observations matching the selected month
and optional subscription plan.

The interpretation as a beginning-of-month cohort depends on the
dataset assumptions above.

### Cancellation-request count

The number of matching observations with cancelled_in_month set to true.

### Cancellation-request rate

Monthly cancellation-request rate (%) =
100 * cancellation-request count / cohort size.

For example, 20 requesting customers among 100 cohort customers gives
20%. This is an illustrative calculation, not a separate project result.

A nonempty cohort with no cancellation requests has a rate of 0%.

An empty cohort has an undefined rate, returned as null and displayed
as No data. It must not be presented as a measured 0%.

### Average viewing hours

Total viewing hours across the selected cohort divided by cohort size.

The denominator includes all selected cohort customers, including those
who requested cancellation.

For an empty cohort, the average is unavailable and displayed as No data.

### Plan comparisons

Comparisons display cohort sizes and cancellation-request counts
alongside rates.

The overall rate uses combined counts, not an unweighted average
of plan rates.

Rates and averages are displayed with up to two decimal places.

## Retention actions

The retention_action table stores reviewed follow-up proposals and their
original context.

The initial proposed segment_description field was not implemented.
The delivered model uses observation_month and plan to identify scope,
with rule_id and rule_version to identify the source rule.

| Field | Storage | Definition and rule |
| --- | --- | --- |
| id | UUID, primary key | Unique identifier supplied by the backend |
| created_at | Timestamp with time zone | Backend-generated creation timestamp in UTC |
| observation_month | Date | Original observation month; first day required |
| plan | Nullable text | Original plan scope; Basic, Standard, Premium or null |
| proposed_action | Text | Nonblank reviewed proposal, maximum 1,000 characters |
| rationale | Text | Nonblank reviewed explanation, maximum 3,000 characters |
| rule_id | Text | Nonblank source-rule identifier, maximum 100 characters |
| rule_version | Integer | Positive source-rule version |
| status | Text | Proposed, In Progress, Completed or Dismissed |

All fields except plan are non-nullable.

### Stored scope and creation restrictions

At storage and response level, a null plan represents All plans.

The current creation API accepts only Basic, Standard or Premium,
because the implemented suggestion rule produces plan-specific proposals.

Selecting All plans on the dashboard does not turn a Premium suggestion
into an All plans action.

The current rule is PLAN_RATE_ABOVE_OVERALL, version 1.

Before creation, the backend verifies that the submitted scope, rule and
version match an applicable suggestion.

The backend generates the identifier and creation timestamp and assigns
the initial status Proposed. Clients cannot supply these fields.

API validation trims outer whitespace from reviewed text and rejects
blank text, null characters and unexpected fields.

### Relationships and multiple proposals

There is no foreign key from retention_action to individual customers
or customer_month records.

An action records segment context; it does not store a membership list.

Several actions may concern the same observation month and plan.
There is no unique constraint on that pair for actions.

Saved-action listing is independent of dashboard filters.
Actions are ordered by created_at descending, then id descending
when creation timestamps are equal.

### Status transitions

| Current status | Meaning | Permitted next statuses |
| --- | --- | --- |
| Proposed | Proposal recorded; work not started | In Progress, Dismissed |
| In Progress | Follow-up work started | Completed, Dismissed |
| Completed | Recorded follow-up work finished | None |
| Dismissed | Proposal set aside | None |

Requesting the already stored status succeeds without changing the action.

The database constraint restricts valid status values.
Transition rules are enforced by the application within a transaction
that locks the selected action before validation and update.

A status update preserves the identifier, original context, proposal,
rationale, rule information and creation timestamp.

There is no separate updated_at column or status-history table.

Reopening terminal actions, editing saved proposal text and deleting
actions are not supported by the delivered workflow.

### Preservation and interpretation

Dashboard filter changes do not rewrite saved action context.

Later rule changes do not automatically rewrite saved rule identifiers,
versions or reviewed text.

The editable rationale is not an immutable audit record of source data.
An action does not store a separate structured snapshot of all counts
used when the draft was opened.

No additional mechanism freezes observations across dashboard display,
review and action creation.

Server-side idempotency is not implemented. Manual retries after an
uncertain save can create another action.

Saving records a proposal; it does not execute an intervention.
Completed records workflow completion, not proven retention improvement.

See [retention actions](retention-actions.md) and
[suggestion rules](retention-suggestion-rules.md).

## Initialization and persistence

The initialization command creates missing tables using SQLAlchemy
metadata. It does not delete existing observations or actions.

It is not a general schema migration system and does not automatically
alter existing table definitions.

PostgreSQL persistence and application restart scenarios are recorded in
[fresh setup verification](fresh-setup-verification.md) and
[integrated verification](final-verification.md).

## Interpretation limits and unfinished requirements

Lower viewing may be associated with cancellation, but association does
not establish causation. Same-month viewing may fall because a customer
requested cancellation.

A future prediction model would need to use information available before
the prediction date. No such model is delivered here.

Synthetic patterns reflect generator assumptions, not independently
verified IVI behaviour.

No statistical significance or real customer-retention effectiveness
is established.

Activity-based filtering and comparisons remain an incomplete E3
requirement, even though activity fields are stored.

Angular CSV upload remains unimplemented; import uses the CLI.

## References

- [Synthetic generation rules](synthetic-data-generation.md)
- [Monthly dashboard](monthly-indicators-dashboard.md)
- [Retention suggestion rules](retention-suggestion-rules.md)
- [Retention actions and historical verification](retention-actions.md)
- [Historical-month verification](historical-month-verification.md)
- [Fresh setup verification](fresh-setup-verification.md)
- [Product backlog](product-backlog.md)