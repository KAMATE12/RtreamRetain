# Sprint 5 Report — Verification and Final Delivery

Student: Emmanuel Kamate
Group: M80-103CB-26
Project: StreamRetain
Sprint: November 30–December 13, 2026
Report updated: December 13, 2026
Parent epic: #13

## Sprint objective

Make the implemented local workflow reproducible, verify important
success and failure scenarios, clarify the delivered scope, and
prepare the final demonstration and reflection.

The planned capacity was 20 hours: 17 hours of estimated tasks and
a 3-hour contingency buffer. These figures are planning estimates,
not measured actual effort. A reliable total of actual effort
is not available.

## Work and current status

| Task | Result | Remaining work |
| --- | --- | --- |
| E5-01, #29 | Integrated workflow verification and evidence published; issue closed. | No additional work identified for this task. |
| E5-02, #30 | Fresh installation verified; setup documentation published; delivery revision 8e21174 passed CI run #70; issue closed and board status Done. | None for this task. |
| E5-03, #31 | README, data definitions, backlog and action documentation reviewed; representative screenshots published; issue closed. | Add the final demonstration link as part of E5-04. |
| E5-04, #32 | Reading notes, report and reflection published in 8e21174; demonstration and reflection submitted; post-upload access, playback and audio confirmed. | Finish documentation review and status reconciliation. The video duration requirement was not met; no instructor exception has been recorded. |


## Delivered functionality

StreamRetain provides:

- CSV validation and transactional import through the CLI.
- Monthly indicators using synthetic customer observations.
- Filtering by observation month and subscription plan.
- Subscription-plan comparisons.
- Rule-based follow-up suggestions.
- Saving proposals with their original context.
- Controlled action-status transitions.
- Empty states and service-error feedback.

The interface badge was updated from Sprint 4 to Sprint 5
and published in commit 8e21174.

## Integrated workflow verification

Commit f87448f added an integration test covering the path from
CSV import to persisted retention actions, together with the
verification record.

The recorded checks include importing observations, retrieving
indicators and suggestions, creating an action, updating its status,
and retrieving persisted results. Re-importing unchanged observations
was also checked.

Automated API integration tests are distinguished from manual browser
checks. Manual verification included API unavailability, recovery
and saved-action persistence after refresh.

See [Integrated workflow verification](final-verification.md).

## Fresh local installation

A separate checkout at commit f87448f was used for the fresh setup:

- Directory: RtreamRetain-fresh-s5.
- Database: streamretain_fresh_s5.
- PostgreSQL host port: 5434.
- Backend port: 8001.
- Frontend port: 4201.
- Separate Docker Compose project and persistent database volume.

The application tables were confirmed empty before importing data.
Both CSV files passed validation before either import started.

The September import inserted 100 observations.
The August import inserted 10 observations.
Neither import reported unchanged observations on this first run.

Manual browser results included:

| Selection | Cohort size | Cancellation requests | Request rate | Average viewing hours |
| --- | ---: | ---: | ---: | ---: |
| September 2026, all plans | 100 | 19 | 19% | 57.14 |
| August 2026, all plans | 10 | 2 | 20% | 18 |
| August 2026, Standard | 4 | 0 | 0% | 20 |
| August 2026, Premium | 2 | 1 | 50% | 30 |

A September Premium proposal was saved and moved from Proposed
to In Progress. Its original context and status remained available
after refresh and after changing dashboard filters.

After stopping and restarting the isolated PostgreSQL container,
both months and the saved action remained available. The existing
working database was not overwritten by this fresh-setup exercise.

See [Fresh setup and CI verification](fresh-setup-verification.md)
and [Setup instructions](setup.md).

## Automated verification evidence

Commit 1904d25 added a PostgreSQL 17 service to the backend CI job,
configured the temporary CI database, enabled database integration
tests, initialized application tables, and checked dependency
consistency.

The frontend job runs tests and a production build.

Recorded results:

- Fresh-installation backend run: 394 passed, 1 warning.
- Frontend run: 79 passed across 4 test files.
- Frontend production build: passed.
- CI run #66 for commit 1904d25: backend and frontend succeeded.
- Backend output in run #66: 394 passed, 1 warning.
- CI run #67 for commit 5a864ba: backend and frontend succeeded.

Evidence:

- [PostgreSQL-enabled CI run #66](https://github.com/KAMATE12/RtreamRetain/actions/runs/47217663827)
- [Documentation commit CI run #67](https://github.com/KAMATE12/RtreamRetain/actions/runs/47251216282)

A Starlette TestClient deprecation warning was recorded.
It did not fail these runs, but remains a dependency-maintenance item.

Selected delivery revision: 8e21174.

[CI run #70](https://github.com/KAMATE12/RtreamRetain/actions/runs/49057819600)
passed for this revision. Both backend and frontend jobs succeeded.
The frontend summary shows 79 passing tests across 4 files.
The backend test count was not visible in the supplied summary screenshot.

Issue #30 was subsequently closed and moved to Done, as confirmed
by the student. Later documentation updates do not change which
revision this CI evidence verifies.

CI success does not establish public deployment or replace manual
browser verification.

## Documentation and screenshots

Commit 5a864ba published the revised setup guide and fresh-setup
verification record.

Commit e91423d published the reviewed README, data definitions,
product backlog, action-documentation update and three screenshots.

A local link check verified 85 file targets across the four reviewed
Markdown documents. That check did not validate external URLs,
section anchors or image rendering.

The three screenshots were opened and checked against their
descriptions. Their rendering on GitHub was also checked manually.

Unrelated local changes, including the existing Sprint 2 report edit,
are excluded from this final documentation update.

## Reading

On December 10, 2026, I completed selected passages from the
publisher's excerpt of The Phoenix Project, 5th Anniversary Edition,
2018, Third Edition:

- Chapter 5, pages 70–73.
- Chapter 7, pages 89–91.
- Chapter 8, pages 99–103.

The reading covered commitments, capacity, work in progress,
constraints, feedback and change management.

I do not claim full-book or full-excerpt reading. This reading
followed most technical implementation and verification work.
It supports reflection and the remaining delivery decisions.

Instructor confirmation that this selected reading scope is sufficient
has not been recorded.

See [Sprint 5 reading notes](sprint-5-reading-notes.md).

## Agile reflection

The reflection discusses planning, feedback, interruptions from other
courses, verification practices and practical improvements.

It also acknowledges that consistent WIP-limit enforcement and
systematic cycle-time measurement are not established by the
available records.

The PDF export was checked to contain one readable A4 page.

- [Reflection source](final-agile-reflection.md)
- [One-page reflection PDF](final-agile-reflection.pdf)

The reflection was written on December 11, before the final recording.
Its presentation-duration statements describe the plan at that time.
The actual recording outcome is documented below.

## Final demonstration

[Published Sprint 5 demonstration](https://github.com/KAMATE12/RtreamRetain/releases/tag/sprint-5-demo)

Reported video details:

- Filename: StreamRetain_Sprint5.mp4.
- Actual duration: 9 minutes 13 seconds.
- Local MP4 size: approximately 805 MB.
- Local ZIP size: approximately 262 MB.

On December 13, 2026, the student confirmed access to the release
without signing in and successful video playback with audio after
download. The published reflection PDF was also checked to contain
one readable A4 page.

The release distributes a demonstration recording. It is not
a publicly hosted application.

### Duration requirement not met

The instructor required a strict duration of 3–5 minutes.
The submitted recording lasts 9 minutes 13 seconds and therefore
does not meet this requirement.

I rehearsed and attempted to focus on essential material, but did
not shorten the final recording sufficiently. An apology and the
actual duration were included in the submission message.

No Sprint 5 duration exception or instructor acceptance of this
deviation has been recorded. A previous Sprint 4 exception, if any,
does not apply automatically.

## Submission evidence

The demonstration link was sent to the course chat
"Software Development: Philosophy and Practice" on December 12, 2026,
at 23:54, according to the student's report.

The student also confirmed that the one-page reflection PDF
was attached.

A screenshot supplied in the working conversation shows the submission
text, release link, actual video duration and apology. The screenshot
does not show the message timestamp or PDF attachment; those details
are supported by the student's confirmation.

The timezone of the reported submission time has not been recorded.
Submission evidence is not evidence of instructor acceptance.

The message stated that the final repository documentation update
was still in progress.

## Retrospective

### What worked

- Explicit acceptance criteria connected implementation and verification.
- A separate database supported fresh-setup checks while preserving
  the working data.
- PostgreSQL integration in CI strengthened repeatable verification.
- Documentation distinguished automated tests, manual observations,
  implemented functionality and remaining limitations.

### What did not work sufficiently

- Unexpected coursework continued to interrupt planned sessions.
- The repeated feedback about concise demonstrations was not
  successfully applied to the final recording.
- Some final documentation remained local when the submission
  message was sent.

### Practical improvements

- Finish one active deliverable before starting another.
- Reassess commitments when unexpected work arrives.
- Capture evidence as each verification step finishes.
- Use a shorter script and check the complete timed recording
  before publication.
- Finalize repository documents before submitting their links.

## Remaining scope and limitations

- Activity filtering remains an incomplete E3 requirement.
- Angular CSV upload remains an unimplemented enhancement.
- Imports use the CLI.
- The application is a local educational prototype.
- Observations are synthetic, not real IVI customer data.
- Monthly cohorts are assumed active at the beginning of the month.
- Cancellation-request rates are descriptive, not churn predictions.
- Suggestions do not establish causation or statistical significance.
- Completed actions do not prove improved customer retention.
- No full-original-MVP or public-hosting completion is claimed.

## Finalization checklist

- [x] Publish the initial report, reading notes, reflection source and PDF in commit 8e21174.
- [x] Publish the Sprint 5 interface badge update in commit 8e21174.
- [x] Add the demonstration and final-document links to the README.
- [ ] Complete the final documentation link and rendering review.
- [x] Confirm anonymous release access and post-download playback with audio.
- [x] Record delivery revision 8e21174 and successful CI run #70.
- [ ] Publish the follow-up documentation reconciliation.
- [x] Complete the final documentation link and rendering review.
- [x] Document the video-duration deviation; no instructor acceptance has been recorded.

## AI assistance

ChatGPT helped explain reading concepts, structure documentation,
prepare the demonstration script and format the reflection PDF.
The student performed the reported local checks, reading, recording
and submission, and is responsible for reviewing the accuracy
of the final records.