# Sprint 4 review and retrospective

Author: Emmanuel Kamate
Group: M80-103CB-26
Sprint: November 16-29, 2026
Report date: November 28, 2026

## Delivery status

Implementation and task-level verification evidence are published.
The student reports posting the demonstration link and accompanying
message in the course chat on November 28, 2026.

S4-06 remains in progress while the report and reading notes are
published, shared in the course chat, and the remaining acceptance
items are reviewed.

## Sprint goal and outcome

The delivered work connects transparent investigation suggestions to
explicitly saved retention actions and persisted status updates.

The sprint also improved interface readability and verified the
existing command-line import and dashboard with an earlier month.

All observations are synthetic. The outcome is a verified educational
workflow, not evidence of improved retention or a completed entire MVP.

## Work delivered

| Task | Delivered result |
|---|---|
| #23 | Transparent suggestions with a rule, rationale and limitations |
| #24 | Explicit action creation and saved-action listing |
| #25 | Validated status transitions and persistence |
| #26 | Readability and responsive presentation improvements |
| #27 | Controlled August import, duplicate handling and month separation |
| #28 | Integrated verification, reading reflection and demonstration; final documentation and delivery review in progress |

Issue #25 and S4-05 issue #27 were reported closed by the student.
Other issue and board statuses must be checked against actual completion.

Epic #12 may be closed only after its acceptance criteria and related
task completion are reviewed. This report does not assert that the
epic has already been closed.

## Scope and planning

The delivery includes cross-cutting interface work and historical-month
verification alongside the retention-action features.

This report does not reconstruct unrecorded changes to the initial
sprint plan. The original planning record remains the reference.

The 26-hour capacity is a planning figure, not recorded actual effort.
Task estimates, including three hours for S4-06, are not actual hours.
A complete actual-effort total was not supplied.

The student intends to complete delivery on November 28, before the
November 29 final-review target. Instructor submission instructions
remain authoritative.

## Verification evidence

### Backend tests and local PostgreSQL checks

The supplied full backend execution enabled STREAMRETAIN_DB_TESTS=1
and ran the following command from the backend directory:

    ..\.venv\Scripts\python.exe -m pytest

Observed result:
393 passed, no skipped tests, one deprecation warning, in 24.07 seconds.

The warning concerned Starlette TestClient use of httpx.
It did not cause a test failure.

This suite includes unit tests, controlled API tests and local
PostgreSQL integration checks. These are not all browser tests.

The existing results were reviewed rather than rerun solely to
increase the number of reported checks.

### Frontend tests

Command from the frontend directory:

    npm.cmd test -- --watch=false

Latest supplied full result:
79 passing tests across four files.

- Indicators service: 14.
- Retention actions service: 14.
- Retention actions panel: 30.
- Indicators panel: 21.

These tests cover controlled frontend behaviour. They do not replace
manual visual, keyboard or browser checks.

### Final production build

Command:

    npm.cmd run build

Observed on November 28, 2026:
Production compilation succeeded in 6.476 seconds.
Initial bundle size: 307.18 kB.
Estimated transfer size: 81.00 kB.

The supplied build timestamp was 2026-11-28T08:21:38.023Z.
The working tree showed no uncommitted application-code changes.
Unrelated local documents and files remained outside this delivery.

### Final integrated browser rehearsal

On November 28, the student reported completing the requested final
dashboard-to-action workflow as a rehearsal for the demonstration.

The requested sequence covered:

1. September and all-plan indicator selection.
2. Plan comparisons and the Premium suggestion.
3. Review of the proposal's rule, rationale and limitations.
4. Review of the original month and plan in the action form.
5. Explicit saving and retrieval in the saved-action list.
6. An allowed transition from Proposed to In Progress.
7. Reload and verification of the persisted action.
8. Switching to August while keeping the saved action's original context.

This is a student-reported manual verification.
No new action identifier or separate detailed console trace was supplied
for this final rehearsal.

### Earlier persistence and failure evidence

Earlier task-level browser evidence covered persistence after reload,
application restart and PostgreSQL restart for the tested action state.

An uncertain status-update response displayed the last confirmed value
and disabled further updates until refresh. A subsequent refresh
confirmed Completed, which also persisted after a page reload.

These earlier observations are reused as task-level evidence.
They are not presented as fresh restart checks performed during the
final rehearsal, nor as coverage of every failure mode.

### Historical-month verification

A controlled fixture introduced ten new August customer-month records.
Expected results were calculated before import.

| Scope | Cohort | Cancellation requests | Rate | Average hours |
|---|---:|---:|---:|---:|
| August, all plans | 10 | 2 | 20% | 18 |
| August, Basic | 4 | 1 | 25% | 10 |
| August, Standard | 4 | 0 | 0% | 20 |
| August, Premium | 2 | 1 | 50% | 30 |
| September, all plans | 100 | 19 | 19% | 57.1351 |

The September average displays as 57.14 hours.

Validation accepted ten records.
Initial import inserted ten observations and left zero unchanged.
Identical reimport inserted zero and left ten unchanged.

Exact comparisons preserved all pre-existing customers, observations
and the two actions present at the time of that check.
The final counts at that time were 110 customers, 110 observations
and two actions. Later demonstration actions may increase action counts.

Browser screenshots and student confirmation covered August all plans,
August Standard, the corresponding comparison tables, and returning to
the September baseline.

### Interface verification

The interface record contains before-and-after evidence, narrow-screen
checks, zoom measurements, keyboard observations and colour contrast
calculations.

These were practical checks, not a complete accessibility audit.
Automated frontend tests and manual browser observations are recorded
separately.

### GitHub Actions

The supplied screenshot for the latest published verification commit
shows:

- Commit: dd505d0.
- Workflow: Starter checks #61.
- Overall result: Success.
- Backend job: Success, 12 seconds.
- Frontend job: Success, 23 seconds.
- Frontend tests: 79 passed across four files.
- Total workflow duration: 26 seconds.

Run:
https://github.com/KAMATE12/RtreamRetain/actions/runs/46124347717

The screenshot does not establish backend test counts or whether
PostgreSQL integration was enabled in CI. Local PostgreSQL evidence
must not be attributed to this workflow without inspecting its setup.

## Published implementation and evidence

| Commit | Purpose |
|---|---|
| 9940b46 | Suggestion implementation |
| 2bc988e | Action creation and listing |
| 7fc2c02 | Atomic status validation and updates |
| 15652e9 | Action publication and CI evidence |
| 4315ac3 | Interface readability improvements |
| ee3d3ce | UI publication and CI evidence |
| d700539 | Zoom and colour contrast verification |
| dd505d0 | Historical fixture and verification documentation |

Repository:
https://github.com/KAMATE12/RtreamRetain

## Retrospective

### What went well

The student reports a clearer understanding of how the application
workflow connects Angular, FastAPI and PostgreSQL.

Tests, browser observations and immediate capture of command results
provided concrete feedback during development.

### Main difficulty

Unexpected assignments from other courses disrupted the planned
schedule. The student reports managing these interruptions.

### Review of previous improvement experiments

The student explicitly confirmed that the following practices helped:

- Keeping a buffer for unexpected work.
- Choosing one clear objective per session.
- Recording commands, results and screenshots immediately.

No numerical productivity gain or precise time saving is claimed.

### Inputs, outputs and error cases before coding

The action workflow has explicit request fields, returned values,
allowed transitions and error outcomes. These provided concrete targets
for implementation and verification.

The student did not provide a separate measurement or explicit personal
assessment of the benefit of defining these contracts before coding.
No measured benefit is claimed.

### Next-sprint improvements

1. Reserve a named delivery session for documentation, video and upload,
   while keeping a buffer for other coursework.
2. Maintain one evidence checklist per task, including expected results,
   error cases, commands, screenshots and publication links.

## Reading takeaway

The student studied Gene Kim's article about the Three Ways at the
beginning of the sprint; the exact reading date was not recorded.

Flow helped frame the complete user-to-database workflow.
Feedback connected tests and understandable interface outcomes.
Continual learning connected controlled experiments to improvements.

See [reading notes](sprint-4-reading-notes.md) for the source,
chronology, applications, limitations and AI-assistance disclosure.

## Demonstration and communication

Release:
https://github.com/KAMATE12/RtreamRetain/releases/tag/sprint-4-demo

Reported duration: 18 minutes 41 seconds.
Reported original MP4 size: approximately 1.59 GB.
Reported ZIP size: approximately 850 MB.

The student reports that the instructor permits exceeding five minutes.
This is permission for the longer duration, not a claim that the
instructor has assessed or accepted the completed work.

The student supplied the release link and subsequently confirmed that
the prepared demonstration message had been posted in the course chat
on November 28, 2026.

A direct course-message link or dated screenshot is not included here.
On November 28, 2026, the student confirmed downloading the ZIP from
GitHub, successfully extracting the video and playing it with sound.
This is a student-reported post-upload verification.

The earlier reported course-message date was November 28.
There is no evidence here establishing that the sprint goal, task list
and board link were posted at sprint start on November 16.

This release distributes a demonstration of a local application.
It is not a public deployment of the application.

The report and reading-note links still need to be shared after their
publication to complete the course submission.

## Limitations and follow-up

- Activity filtering remains deferred under E3.
- An Angular CSV-upload interface is not delivered.
- No real retention-manager study or retention-effectiveness result.
- No reopening, deletion or full status-history interface for actions.
- No automatic customer intervention.
- No authentication added by this sprint.
- Synthetic historical observations do not represent real IVI history.
- Sprint 2 distribution follow-up remains separate.
- This task does not automatically complete E5 or close E3.

## Remaining delivery checklist

- [ ] Publish these reading notes and this report.
- [ ] Share their links in the course chat.
- [ ] Attach available course-chat submission evidence.
- [x] Record post-upload video access, extraction, audio and playback checks.
- [ ] Attach the course-schedule reading reference and confirm submission timing.
- [ ] Review all task and board statuses against acceptance criteria.
- [ ] Review Epic #12 criteria before confirming closure.
- [ ] Carry deferred requirements and remaining delivery work into Sprint 5 planning.

## Related documents

- [Sprint 4 plan](sprint-4-plan.md)
- [Product backlog](product-backlog.md)
- [Suggestion rules](retention-suggestion-rules.md)
- [Retention actions](retention-actions.md)
- [UI verification](sprint-4-ui-verification.md)
- [Historical verification](historical-month-verification.md)
