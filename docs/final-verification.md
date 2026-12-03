# Final verification record

Project: StreamRetain
Task: E5-01, issue #29
Sprint: November 30–December 13, 2026
Evidence reviewed: December 3, 2026

## Scope and status

Existing verification was reviewed to identify important gaps.
One integration scenario was added to connect CSV import, analysis,
suggestion retrieval, action creation and persisted status updates.

The new test passed locally.
Manual browser evidence confirms dashboard failure and recovery.
Saved-action list recovery still needs explicit confirmation.

Publication and acceptance review remain pending.
This record does not certify the entire original MVP as complete.

## Evidence categories

- Unit and controlled HTTP tests check specific behaviour.
- PostgreSQL integration tests use real SQL in isolated schemas.
- Angular component tests use controlled HTTP responses.
- Manual browser observations check the running interface.
- GitHub Actions runs only the checks configured in its workflow.

These categories are not interchangeable.

## Existing coverage reviewed

| Scenario | Evidence |
|---|---|
| Invalid CSV before database access | test_csv_import.py asserts failure, no engine access and unchanged source bytes |
| Import conflict | test_csv_import_integration.py verifies rollback and preservation of the original observation |
| Database write failure | Import integration test verifies that new customers and observations are rolled back |
| Action commit failure | test_retention_actions_api.py verifies HTTP 503, no success response and no automatic retry |
| Empty action list versus failed loading | API and Angular tests distinguish successful empty results from errors |
| Invalid form values and failed saves | Angular action-panel tests verify validation and preservation of entered text |
| Uncertain status response | Angular action-panel tests require refresh and retain the last confirmed status |
| Month and plan selection | Existing integration and component tests check scope and expected values |
| Persistence and historical import | Earlier manual and PostgreSQL evidence remains in the related task documents |

This is a targeted review, not a code-coverage percentage or an
assertion that every possible failure has been tested.

## New integrated PostgreSQL scenario

File:
backend/tests/test_retention_actions_api_integration.py

Test:
test_csv_to_persisted_action_workflow

The existing action_engine fixture creates a unique PostgreSQL schema.
Both the importer and API use that schema.
Cleanup removes only the test schema.

The test invokes the import command's Python entry point and FastAPI
TestClient. It is not a subprocess CLI test or a browser end-to-end test.

### Controlled input

| Scope | Cohort | Cancellation requests | Rate | Average hours |
|---|---:|---:|---:|---:|
| September, all plans | 4 | 1 | 25% | 25 |
| September, Basic | 2 | 0 | 0% | 15 |
| September, Premium | 2 | 1 | 50% | 35 |
| August, Standard | 1 | 0 | 0% | 5 |

These are isolated test observations, not the working dashboard data.

### Assertions

The scenario verifies:

1. CSV import inserts five observations.
2. Both months are discoverable in descending order.
3. September summary and plan comparisons match expected counts.
4. Premium selection returns its own summary and comparison.
5. The Premium suggestion retains the all-plan September reference.
6. An action created from the returned suggestion starts as Proposed.
7. An allowed update changes its status to In Progress.
8. A new API client after connection-pool disposal retrieves the action.
9. Switching to August and back preserves monthly separation.
10. Identical reimport inserts zero observations and leaves five unchanged.
11. Customer and observation snapshots remain unchanged after analysis,
    action operations and reimport.
12. The saved action and original CSV bytes remain unchanged by reimport.

### Execution and result

Run from backend with STREAMRETAIN_DB_TESTS=1:

    ..\.venv\Scripts\python.exe -m pytest tests/test_retention_actions_api_integration.py -k "csv_to_persisted_action_workflow" -v

Observed result:

- 1 passed.
- 34 deselected.
- 1 Starlette TestClient deprecation warning.
- Duration: 2.07 seconds.
- Python 3.12.10; pytest 9.1.1; Windows.

The 34 deselected tests were not executed by this command.

The first attempt was made while PostgreSQL was stopped and failed.
After PostgreSQL was started, the same test passed without a reported
test-code correction. The initial failure is recorded as an environment
prerequisite issue, not hidden or counted as a successful run.

## Manual browser: FastAPI unavailable and dashboard recovery

Environment:
Windows browser, local Angular application at http://127.0.0.1:4200.

The student supplied screenshots identified as before, during and after
stopping FastAPI.

Before interruption, September and All plans displayed:

- Cohort: 100.
- Cancellation requests: 19.
- Cancellation-request rate: 19%.
- Average viewing hours: 57.14.

During the interruption:

- The dashboard displayed:
  "Unable to load the dashboard results. Please try again."
- A "Try again" button was visible.
- Indicator cards were not replaced by invented zero results.
- The saved-action area displayed:
  "Unable to load saved actions. Use Refresh saved actions to try again."
- The refresh control remained available.
- Synthetic-data and interpretation notices remained visible.

The after-recovery screenshot shows the same September summary:
100, 19, 19%, and 57.14 hours.

The screenshots establish the displayed states, not the exact HTTP
status, response timing or button-click sequence.

A recovered saved-action list is visible in the supplied screenshots.


No application-code change was required for this observed scenario.

## CI configuration reviewed

The supplied .github/workflows/checks.yml runs:

Backend:
- Python 3.12.
- Installation from backend/requirements.txt.
- python -m pytest.

Frontend:
- Node.js 24.
- npm ci.
- npm test -- --watch=false.
- npm run build.

The supplied workflow does not provision PostgreSQL or enable
STREAMRETAIN_DB_TESTS=1.

Four integration modules have module-level skip conditions requiring
that environment variable. The new scenario is in one of those modules.

Therefore, the current CI configuration does not execute this new
PostgreSQL scenario. Improving delivery CI is tracked under E5-02, #30.

No real-browser end-to-end test invocation appears in the supplied
workflow or frontend scripts.

## Historical results reused

Earlier supplied results include:

- Full local backend suite: 393 passed with PostgreSQL integration enabled.
- Frontend suite: 79 passed across four files.
- Production build on November 28: passed.
- Historical-month import and identical reimport: passed.
- Prior action persistence and uncertain-response browser checks.

These are historical results from before the new test.
A new full-suite count is not claimed.

Only a test file changed for this task; application and frontend code
were not changed. Unchanged frontend checks were not repeated solely
to increase reported verification counts.

## Limitations and follow-up

- Confirm saved-action list recovery after restarting FastAPI.
- Attach browser screenshots to issue #29.
- Publish the test and this record, then record the commit.
- Review acceptance evidence before closing #29.
- Improve PostgreSQL CI coverage and verify fresh setup under #30.
- Verify the final delivery commit during the delivery review.
- Activity filtering remains an unfinished E3 requirement.
- Angular CSV upload remains unimplemented.
- No real customer-retention effectiveness or full accessibility audit
  is established by these checks.

## Related records

- [Sprint 5 plan](sprint-5-plan.md)
- [Retention actions](retention-actions.md)
- [UI verification](sprint-4-ui-verification.md)
- [Historical month verification](historical-month-verification.md)
- [Sprint 4 report](sprint-4-report.md)
- [E5-01 issue](https://github.com/KAMATE12/RtreamRetain/issues/29)
