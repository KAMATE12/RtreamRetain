# Sprint 5 plan

Project: StreamRetain
Student: Emmanuel Kamate
Group: M80-103CB-26
Sprint: November 30–December 13, 2026
Planning date: November 30, 2026

## Goal

Prepare a reproducible and clearly documented StreamRetain delivery,
verify the main workflow and important failures, and present the
implemented scope, remaining limitations and Agile lessons learned.

## Course requirements

The supplied course schedule identifies Sprint 5 as "Final straight":

- Polishing.
- Final demonstration of 3–5 minutes.
- A one-page reflection.
- Reading: The Phoenix Project by Gene Kim, Kevin Behr and George Spafford.

The schedule excerpt does not specify chapters.
The Sprint 4 video-duration exception is not automatically applied here.

## Capacity and commitment

The student confirmed 20 hours of available capacity.
This is planned capacity, not actual time spent.

| Task | Issue | Estimate |
|---|---|---:|
| E5-01 — Integrated workflow and failure scenarios | [#29](https://github.com/KAMATE12/RtreamRetain/issues/29) | 4 h |
| E5-02 — Fresh local setup and delivery CI | [#30](https://github.com/KAMATE12/RtreamRetain/issues/30) | 5 h |
| E5-03 — Delivery documentation and limitations | [#31](https://github.com/KAMATE12/RtreamRetain/issues/31) | 3 h |
| E5-04 — Reading, final demonstration and reflection | [#32](https://github.com/KAMATE12/RtreamRetain/issues/32) | 5 h |
| Contingency | — | 3 h |
| Total | | 20 h |

Estimates include each task's verification and documentation.
Do not count the same verification work twice.
Review scope if substantial defects exceed the available buffer.

Parent epic:
[E5 — Delivery and final review #13](https://github.com/KAMATE12/RtreamRetain/issues/13).

## Starting evidence

The latest supplied published documentation commit is eb971f2.
Earlier evidence includes:

- 393 passing local backend tests with PostgreSQL integration enabled.
- 79 passing frontend tests.
- A successful production build on November 28, 2026.
- Manual action persistence and uncertain-response checks.
- Interface, narrow-screen and zoom verification.
- August import, identical reimport and September-preservation checks.

These are historical results, not new Sprint 5 executions.
They do not establish which checks run in CI for the final delivery commit.

## Execution order

1. Start E5-01 by mapping existing coverage and identifying important gaps.
2. Begin reading early and record the actual sections and dates.
3. Perform E5-02 in a separate environment.
4. Update documentation as verified setup and test results become available.
5. Select the delivery commit and verify its configured automated checks.
6. Record the final demo, publish the reflection and submit the materials.

Keep one main implementation or verification task in progress at a time.
Capture commands, results and evidence immediately.

## Verification strategy

- Reuse relevant existing evidence when code and conditions are unchanged.
- Add meaningful tests for important uncovered behaviour.
- Distinguish unit tests, controlled HTTP tests, PostgreSQL integration,
  manual browser checks and GitHub Actions.
- Verify CLI import, indicators, comparisons, action creation and status updates.
- Cover invalid imports, empty data and unavailable services.
- Record defects rather than modifying data to conceal them.

## Fresh setup and data preservation

Use a separate checkout, dependencies and PostgreSQL database or volume.
Do not delete, reset or overwrite the working project's observations.
Record prerequisites, startup, testing and shutdown commands.
Document platform limitations and any manual setup steps.

## Reading

The student currently has no access to the complete book.

Start with the publisher's legal excerpt:
https://reader.itrevolution.com/library/phoenix-project-extra-excerpt

Record the edition if identifiable, exact sections, actual reading dates,
personal understanding, project applications and AI assistance.

Do not claim full-book reading.
Clarify the expected scope with the instructor if the excerpt is insufficient.

## Scope decisions and unfinished requirements

Activity-based filtering and comparisons remain an incomplete E3
requirement. They are outside this 20-hour delivery commitment.

Angular CSV upload remains an unimplemented usability enhancement.
The existing CLI remains the delivered import interface.

These omissions must stay visible in the backlog and final presentation.
Do not claim completion of the entire originally planned MVP.

No public application-hosting commitment is included.
A downloadable video is not an application deployment.

## Planned records

- docs/final-verification.md
- docs/fresh-setup-verification.md
- Updated README and relevant setup/data documentation.
- docs/sprint-5-reading-notes.md
- docs/sprint-5-report.md
- docs/final-agile-reflection.md
- One-page PDF export of the reflection.
- Final demonstration and course-chat submission evidence.

## Completion review

- [ ] Main workflow and important failures have traceable evidence.
- [ ] Fresh local setup is verified without affecting working data.
- [ ] Configured automated checks pass for the selected delivery commit.
- [ ] Documentation explains how to start, test and stop the application.
- [ ] Synthetic-data assumptions and unfinished requirements are explicit.
- [ ] Actual reading and its applications are documented.
- [ ] Final English demo duration is recorded.
- [ ] Video access, playback and audio are checked after upload.
- [ ] One-page Agile reflection is published.
- [ ] Required materials are submitted and submission evidence recorded.
- [ ] Task, epic and board statuses match actual acceptance results.

Close E5 only after its acceptance criteria are reviewed.
This sprint does not automatically close E3.
No real customer-retention effectiveness is claimed.

## Communication

At sprint start, post the goal, task list and board link in the course chat.
Record the actual posting date and available message evidence afterward.
Preparing this plan does not establish that the message has been sent.

Board:
https://github.com/users/KAMATE12/projects/3
