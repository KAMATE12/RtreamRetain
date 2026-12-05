# Product backlog

Project: StreamRetain

Status review: December 4, 2026.

This backlog distinguishes implemented functionality, historical planning
commitments and remaining delivery work. Estimates are not actual effort.

## Product goal

Help a retention manager explore cancellation patterns in synthetic
streaming data, compare customer segments and organise proposed
retention actions.

StreamRetain is an educational project inspired by a fictional
streaming-platform scenario. It is not an official IVI product.

## Target user, problem and proposed value

### Target user

A retention manager at a fictional streaming platform.

The manager inspects observations and organises follow-up actions.
Subscribers are the subjects of the analysis, not the primary users
of the application.

### Problem

The manager needs to compare cancellation patterns across customer
groups and maintain a clear record of proposed investigations.

Reviewing individual records alone makes it difficult to compare groups
and organise follow-up work.

### Proposed value

StreamRetain brings indicators, subscription-plan comparisons and
action tracking into one workflow.

The expected benefit is clearer investigation and better-organised
follow-up. Reduced real customer cancellations are not an established
result of the project.

### Assumptions

The user profile and problem statement are educational hypotheses.
They are not findings from interviews with IVI employees.

All customer observations are synthetic. Generated patterns do not
establish actual cancellation causes or retention effectiveness at IVI.

## Current delivery summary

| Area | Delivered scope | Remaining work |
| --- | --- | --- |
| Data import | Synthetic generation, validation and transactional CLI import | Angular CSV upload is an unimplemented enhancement |
| Dashboard | Monthly indicators, month and plan selection, interface states | Final documentation review |
| Comparisons | Subscription-plan comparisons with counts and rates | Activity-based filtering and comparisons remain incomplete |
| Suggestions and actions | Transparent suggestions, reviewed action creation, listing and status updates | No reopening, saved-text editing, deletion or automatic intervention |
| Verification and delivery | Integrated verification, fresh setup and PostgreSQL-enabled CI | Final documentation, reading, demonstration, reflection and delivery revision review |

The entire originally planned MVP is not claimed complete.
E3 remains incomplete because activity-based filtering and comparisons
have not been delivered.

## MVP features

### F1 — Data import

Import synthetic customer-month records from CSV, validate their
structure and values, and store valid records in PostgreSQL.

Delivered behaviour:

- Valid records can be imported through the CLI.
- Invalid records produce validation messages.
- Repeated identical imports do not create duplicate observations.
- Conflicting observations reject the transaction.
- Historical observations remain associated with their own month.
- August and September were verified through the integrated workflow.

Historical-month verification was completed during Sprint 4.
A separate fresh-database import was verified during Sprint 5.

CSV upload through Angular remains an unimplemented usability enhancement.

Main epic:
[E2 Synthetic customer data](https://github.com/KAMATE12/RtreamRetain/issues/10).

Evidence:
- [Historical-month verification](historical-month-verification.md)
- [Fresh setup verification](fresh-setup-verification.md)
- [Current import instructions](setup.md)

### F2 — Customer dashboard

Display cohort sizes, cancellation-request counts, cancellation-request
rates and average viewing hours for a selected observation month.

Delivered behaviour:

- Calculations are checked against controlled datasets.
- Users select a month and subscription-plan scope.
- Loading, empty-data and error states are distinguished.
- An empty cohort produces an unavailable rate displayed as No data.
- A nonempty cohort with no cancellation requests has a rate of 0%.

Imported observations are assumed to represent customers active at
the beginning of the month.

Customers joining during the month are outside that starting cohort.
Customers requesting cancellation during the month remain in its
denominator.

These are modelling assumptions, not independently verified real
subscription histories.

Main epic:
[E3 Customer analysis dashboard](https://github.com/KAMATE12/RtreamRetain/issues/11).

### F3 — Segment comparisons

Original requirement: filter and compare groups by subscription plan
and activity using documented grouping rules.

Delivered during Sprint 3:

- Observation-month and subscription-plan selection.
- Subscription-plan comparisons.
- Counts and denominators displayed alongside rates.
- Overall rates calculated from combined counts.
- Coordinated loading and display of summary and comparisons.
- Interpretation limits explaining that association is not causation.

Remaining requirement:

- Define activity-grouping rules.
- Implement and test activity-based filtering and comparisons.
- Preserve clear denominators and interpretation limits.

This requirement remains visible under E3 and is outside the committed
20-hour Sprint 5 delivery plan. Its exclusion from that plan does not
make it complete or optional within the original MVP scope.

Separate database reads do not guarantee a shared transactional snapshot
during a concurrent import.

Main epic:
[E3 Customer analysis dashboard](https://github.com/KAMATE12/RtreamRetain/issues/11).

### F4 — Retention suggestions and action tracking

Delivered during Sprint 4:

- Suggestions identify their rule, version, scope and rationale.
- The manager reviews a suggestion before explicitly saving an action.
- Saved actions retain their original month, plan and rule context.
- New actions start as Proposed.
- Saved actions and status updates persist.
- Invalid input and unsuccessful requests produce feedback.
- Saved actions remain independent of current dashboard filters.

Allowed transitions:

| Current status | Permitted next statuses |
| --- | --- |
| Proposed | In Progress, Dismissed |
| In Progress | Completed, Dismissed |
| Completed | None |
| Dismissed | None |

Completed records finished follow-up work. It does not establish
improved customer retention.

Main epic:
[E4 Retention action workflow](https://github.com/KAMATE12/RtreamRetain/issues/12).

E4 was reviewed and closed after Sprint 4 delivery.

## Priority order and rationale

- P0: necessary for the core workflow and its foundations.
- P1: follows the foundations but remains required for the planned
  MVP or final delivery.

P1 does not mean optional.

E1 establishes the product scope and technical foundation.
E2 provides validated observations.
E3 makes those observations understandable.
E4 organises proposed follow-up actions.
E5 strengthens verification and prepares final delivery.

Testing and documentation continue throughout development.
Scope changes must remain explicit.

## Epics and task breakdown

### E1 — Product and foundation

Epic:
[#9](https://github.com/KAMATE12/RtreamRetain/issues/9)

Priority: P0.
Delivered during Sprint 1.

Tasks:

- [S1-01 — Repository and board](https://github.com/KAMATE12/RtreamRetain/issues/1)
- [S1-02 — Target user and backlog](https://github.com/KAMATE12/RtreamRetain/issues/2)
- [S1-03 — Development environment](https://github.com/KAMATE12/RtreamRetain/issues/3)
- [S1-04 — FastAPI skeleton](https://github.com/KAMATE12/RtreamRetain/issues/4)
- [S1-05 — Angular and API connection](https://github.com/KAMATE12/RtreamRetain/issues/5)
- [S1-06 — PostgreSQL and data model](https://github.com/KAMATE12/RtreamRetain/issues/6)
- [S1-07 — Setup and integrated verification](https://github.com/KAMATE12/RtreamRetain/issues/7)
- [S1-08 — Reading and sprint review](https://github.com/KAMATE12/RtreamRetain/issues/8)

### E2 — Synthetic customer data

Epic:
[#10](https://github.com/KAMATE12/RtreamRetain/issues/10)

Priority: P0.
Implementation delivered during Sprint 2.

Tasks:

- [E2-01 — Synthetic generator](https://github.com/KAMATE12/RtreamRetain/issues/14)
- [E2-02 — CSV validation](https://github.com/KAMATE12/RtreamRetain/issues/15)
- [E2-03 — PostgreSQL import](https://github.com/KAMATE12/RtreamRetain/issues/16)
- [S2-04 — Reading and delivery](https://github.com/KAMATE12/RtreamRetain/issues/17)

The importer validates the complete file before writing.
Identical observations remain unchanged.
Conflicting observations reject the import.

The additional Sprint 2 GitHub Release distribution follow-up remains
separate from Sprint 5 implementation and verification.

### E3 — Customer analysis dashboard

Epic:
[#11](https://github.com/KAMATE12/RtreamRetain/issues/11)

Priority: P0.
Core dashboard delivered during Sprint 3.
Epic remains open for activity-based filtering and comparisons.

Completed task issues:

- [E3-01 — Monthly indicators and API](https://github.com/KAMATE12/RtreamRetain/issues/18)
- [E3-02 — Angular indicators and states](https://github.com/KAMATE12/RtreamRetain/issues/19)
- [E3-03 — Month and plan filters](https://github.com/KAMATE12/RtreamRetain/issues/20)
- [E3-04 — Plan comparisons](https://github.com/KAMATE12/RtreamRetain/issues/21)
- [S3-05 — Reading and delivery](https://github.com/KAMATE12/RtreamRetain/issues/22)

Completed E3-03 work includes month and plan filters, not activity filters.

Do not close E3 or describe its remaining requirement as delivered.

### E4 — Retention action workflow

Epic:
[#12](https://github.com/KAMATE12/RtreamRetain/issues/12)

Priority: P1.
Delivered during Sprint 4, November 16–29, 2026.
Epic closed after acceptance review.

The earlier tentative Sprint 3 allocation was revised after delivery
of the dashboard foundations.

Dependencies:
- Validated data from E2.
- Indicators and subscription-plan comparisons from E3.

Completed Sprint 4 tasks:

- [E4-01 — Transparent suggestion rules](https://github.com/KAMATE12/RtreamRetain/issues/23)
- [E4-02 — Action creation and listing](https://github.com/KAMATE12/RtreamRetain/issues/24)
- [E4-03 — Status updates and persistence](https://github.com/KAMATE12/RtreamRetain/issues/25)
- [S4-04 — Interface improvements](https://github.com/KAMATE12/RtreamRetain/issues/26)
- [S4-05 — Historical-month verification](https://github.com/KAMATE12/RtreamRetain/issues/27)
- [S4-06 — Reading and sprint delivery](https://github.com/KAMATE12/RtreamRetain/issues/28)

Evidence:
- [Sprint 4 review](sprint-4-report.md)
- [Suggestion rules](retention-suggestion-rules.md)
- [Retention actions](retention-actions.md)
- [UI verification](sprint-4-ui-verification.md)
- [Historical-month verification](historical-month-verification.md)

### E5 — Delivery and final review

Epic:
[#13](https://github.com/KAMATE12/RtreamRetain/issues/13)

Priority: P1.
Current delivery focus: Sprint 5.
Epic remains open.

Dependencies: implemented foundations and workflows from E1–E4.
The remaining E3 activity requirement is explicitly excluded from the
Sprint 5 commitment and remains unfinished.

| Task | Estimate | Status at this review |
| --- | --- | --- |
| [E5-01 — Integrated workflow and failures](https://github.com/KAMATE12/RtreamRetain/issues/29) | 4 hours | Completed and closed |
| [E5-02 — Fresh setup and CI](https://github.com/KAMATE12/RtreamRetain/issues/30) | 5 hours | Technical verification and setup documentation complete; final delivery-commit check pending |
| [E5-03 — Delivery documentation](https://github.com/KAMATE12/RtreamRetain/issues/31) | 3 hours | Documentation work underway |
| [E5-04 — Reading, final demo and reflection](https://github.com/KAMATE12/RtreamRetain/issues/32) | 5 hours | Remaining delivery work |

E5-01 includes automated integration verification and manual browser
failure/recovery checks. It does not establish an automated browser
end-to-end suite.

E5-02 verified a separate local checkout and database, imports, action
persistence and restart behaviour. PostgreSQL integration tests are now
enabled in GitHub Actions.

The final delivery revision has not yet been selected.
Its configured checks must pass before the remaining E5-02 acceptance
item is marked complete.

E5-03 covers current documentation, definitions, screenshots, links and
clear limitations. Existing unrelated local changes must be preserved.

E5-04 includes actual reading notes, the final English demonstration,
the one-page Agile reflection and required submission evidence.

Existing task-level tests do not automatically complete final delivery.

## Historical Sprint 4 commitment

Sprint dates: November 16–29, 2026.
Planned capacity: 26 hours.

| Task | Original estimate |
| --- | --- |
| E4-01 — Transparent suggestion rules | 4 hours |
| E4-02 — Action creation and listing | 7 hours |
| E4-03 — Status updates and persistence | 4 hours |
| S4-04 — Interface improvements | 4 hours |
| S4-05 — Historical-month verification | 1 hour |
| S4-06 — Reading and sprint delivery | 3 hours |
| Contingency | 3 hours |
| Total capacity | 26 hours |

These are historical planning estimates, not recorded actual effort.

S4-04 covered layout, readability and presentation.
S4-05 covered historical import and multiple-month verification.
S4-06 covered sprint-level learning and delivery.

Actual outcomes and evidence are recorded in the
[Sprint 4 report](sprint-4-report.md).
The [Sprint 4 plan](sprint-4-plan.md) preserves the planning context.

## Sprint 5 commitment

Sprint dates: November 30–December 13, 2026.
Planned capacity: 20 hours.

| Allocation | Estimate |
| --- | --- |
| E5-01 | 4 hours |
| E5-02 | 5 hours |
| E5-03 | 3 hours |
| E5-04 | 5 hours |
| Contingency | 3 hours |
| Total capacity | 20 hours |

The 17 task hours and 3-hour buffer are estimates.
They must not be reported as actual time spent without a supporting log.

Priorities:

1. Verify the integrated workflow and important failures.
2. Verify a fresh setup and improve CI.
3. Finalize documentation and representative screenshots.
4. Record actual reading and project applications.
5. Produce the final demonstration and one-page reflection.
6. Select the delivery revision and check its configured CI.
7. Submit the required materials and record evidence.

The final demonstration targets 3–5 minutes unless the instructor
explicitly accepts another duration for Sprint 5.
Earlier sprint exceptions are not automatically reused.

The student currently has no access to the complete assigned book.
Legally accessible excerpts may support reading, with exact sections
and actual dates recorded. Do not claim full-book reading.
Clarify the expected scope with the instructor if needed.

See the [Sprint 5 plan](sprint-5-plan.md).

## Additional usability backlog

### CSV upload through Angular

Status: proposed enhancement; not implemented.
Outside the current 20-hour Sprint 5 commitment.

Possible future scope:

- Select a CSV file in the interface.
- Submit it through a documented API.
- Reuse validation and transactional import rules.
- Display validation errors and import results.
- Refresh available months after successful import.
- Test file limits, failures and repeated submissions.

Estimate and prioritise this work before committing it to a sprint.

The existing CLI remains the delivered import interface.

## Tracking rules

Project board:
[StreamRetain — Semester Project](https://github.com/users/KAMATE12/projects/3)

Sprint dates:

- Sprint 1: October 5–18, 2026.
- Sprint 2: October 19–November 1, 2026.
- Sprint 3: November 2–15, 2026.
- Sprint 4: November 16–29, 2026.
- Sprint 5: November 30–December 13, 2026.

Rules:

- Epic issues group work; they are not extra implementation tasks.
- Keep the Sprint field empty on epic summary issues.
- Assign the relevant sprint to task issues.
- Planning identifiers such as E4-01 are not GitHub issue numbers.
- Add actual task links after issue creation.
- Do not double-count implementation and delivery work.
- Keep one main implementation or verification task active at a time.
- Make waiting acceptance items explicit when moving to another task.
- Close tasks only after reviewing their acceptance evidence.
- Close an epic only when all required acceptance criteria are met.
- Preserve historical results and distinguish them from new executions.
- Creating an issue or plan does not establish implementation.
- Estimates and capacity are not actual effort.
- Document AI assistance accurately where used.

## Scope boundaries

The original MVP scope includes data import, a dashboard, segment
comparisons and rule-based suggestions with action tracking.

The delivered subset is described above. Remaining activity-based
filtering and comparisons prevent a claim that the entire original
MVP is complete.

Excluded activities:

- Access to real IVI data or internal systems.
- Video streaming.
- Payment processing or subscription changes.
- Automated customer messaging.
- Distributed Big Data infrastructure.
- A mandatory machine-learning prediction model.

Machine learning remains an optional future learning extension.

Public application hosting is not delivered.
A downloadable demonstration video is not a hosted application.

Delivery documentation must explain local access, prerequisites,
startup, tests and shutdown.

Closing E5 does not automatically close E3 or establish real-world
retention effectiveness.

## References

- [Data definitions](data-design.md)
- [Setup instructions](setup.md)
- [Sprint 1 plan](sprint-1-plan.md)
- [Sprint 2 plan](sprint-2-plan.md)
- [Sprint 3 plan](sprint-3-plan.md)
- [Sprint 3 report](sprint-3-report.md)
- [Sprint 4 plan](sprint-4-plan.md)
- [Sprint 4 report](sprint-4-report.md)
- [Sprint 5 plan](sprint-5-plan.md)
- [Dashboard documentation](monthly-indicators-dashboard.md)
- [Suggestion rules](retention-suggestion-rules.md)
- [Retention actions](retention-actions.md)
- [Historical-month verification](historical-month-verification.md)
- [Integrated verification](final-verification.md)
- [Fresh setup and CI verification](fresh-setup-verification.md)