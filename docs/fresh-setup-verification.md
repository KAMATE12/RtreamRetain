# Fresh local setup and CI verification

## Purpose

Sprint 5 — E5-02, issue #30.

Verify a separate local installation, the main application workflow,
persistence after restart, and PostgreSQL integration tests in CI.

## Environment and revisions

The fresh installation used commit f87448f in:
C:\Users\LAPTOP\Projects\RtreamRetain-fresh-s5

It used separate Python and frontend dependencies on the student's
existing Windows 10 computer.

Recorded versions:
- Python 3.12.10.
- Node.js 24.21.0.
- npm 11.19.0.
- Docker Engine 29.8.2.
- Docker Compose 5.5.1.
- PostgreSQL 17.

The isolated environment used:
- Compose project: streamretain-fresh-s5.
- Database: streamretain_fresh_s5.
- PostgreSQL: 127.0.0.1:5434.
- FastAPI: 127.0.0.1:8001.
- Angular: 127.0.0.1:4201.
- Volume: streamretain-fresh-s5_postgres_data.

Local configuration files contained separate database credentials.
No password is included in this report.

The original working database was not reset or overwritten.

## Installation and local automated checks

Backend dependencies were installed from backend/requirements.txt.
The dependency consistency check reported no broken requirements.

Frontend dependencies were installed with npm ci.

Application tables were initialized using python -m app.init_db.

Recorded results:
- Backend with STREAMRETAIN_DB_TESTS=1:
  394 passed, 1 warning in 10.18 seconds; no skipped tests.
- Frontend:
  79 passed across 4 test files.
- Frontend production build:
  Passed in 12.497 seconds.
- Initial bundle:
  307.18 kB raw; estimated transfer size 81.00 kB.

The backend tests include PostgreSQL integration checks.
Frontend component/service tests are distinct from manual browser checks.

## Empty state and CSV imports

Before importing, the database destination was checked:
127.0.0.1:5434, database streamretain_fresh_s5.

All application tables were empty:
- customer: 0.
- customer_month: 0.
- retention_action: 0.

The browser displayed no available months, zero counts, "No data"
for rates and averages, and no saved actions.

Both CSV files were validated before importing:
- September 2026: 100 valid records.
- August 2026: 10 valid records.

Import results:
- September: 100 inserted observations, 0 unchanged.
- August: 10 inserted observations, 0 unchanged.

Validation itself did not write data to the database.

## Manual dashboard verification

Recorded browser results:

| Month | Plan | Cohort | Cancellation requests | Rate | Average hours |
| --- | --- | --- | --- | --- | --- |
| 2026-09 | All plans | 100 | 19 | 19% | 57.14 |
| 2026-08 | All plans | 10 | 2 | 20% | 18 |
| 2026-08 | Standard | 4 | 0 | 0% | 20 |
| 2026-08 | Premium | 2 | 1 | 50% | 30 |

The connection panel showed FastAPI and PostgreSQL as Connected.

## Action creation and persistence

A September Premium suggestion was reviewed and explicitly saved.

Action details:
- ID: 814f4e11-7a5c-47b6-aba7-ceb84ce851e0.
- Created: 2026-12-03 20:22:39 UTC.
- Observation month: September 2026.
- Plan: Premium.
- Rule: PLAN_RATE_ABOVE_OVERALL, version 1.

The action was created as Proposed, then updated to In Progress.

After refreshing, the same action remained visible as In Progress.
After selecting August in the dashboard, the action retained its
original September/Premium context.

## Restart verification

The fresh application processes were stopped and restarted.

The isolated PostgreSQL container was stopped without deleting its volume.
Docker reported Exited (0).

The same container was restarted and became Healthy.
Its port mapping remained 127.0.0.1:5434->5432/tcp.

After restart and browser refresh:
- September still displayed 100 customers and 19 cancellation requests.
- August still displayed 10 customers and 2 cancellation requests.
- The same saved action remained In Progress.
- Its original month, plan and identifier were preserved.

No CSV reimport or action recreation was needed.

## GitHub Actions verification

CI configuration commit: 1904d25.
Workflow: Starter checks #66.

Evidence:
https://github.com/KAMATE12/RtreamRetain/actions/runs/47217663827

The updated workflow provisions PostgreSQL 17, initializes application
tables and enables STREAMRETAIN_DB_TESTS=1.

Recorded results:
- Workflow: Success, 35 seconds.
- Backend: 394 passed, 1 warning in 2.47 seconds; no skipped tests.
- Frontend: 79 passed across 4 files.
- Production build: included in the successful frontend job.

Earlier CI runs did not enable PostgreSQL integration tests.

The fresh local checks used f87448f; the successful updated CI used
1904d25. The latter change concerns the workflow, not application code.

Manual browser and restart checks are separate from automated CI checks.

## Warnings and limitations

The backend suite emitted a Starlette TestClient/httpx deprecation
warning. It did not fail the tests and remains unresolved.

npm reported dependency install-script warnings during installation.
Frontend tests and the production build subsequently passed.

This verification used a separate checkout on an existing Windows
machine. It does not establish compatibility with every platform.

The PostgreSQL image is not pinned to a digest, and Python requirements
do not provide a complete transitive dependency lock.

Table initialization is not a schema migration system.

Browser checks remain manual.

Activity-based filtering/comparisons remain unfinished E3 requirements.
Angular CSV upload is unimplemented; imports use the CLI.

The application is accessed locally. No public hosting is established.

All observations are synthetic. Saved actions and completed workflows
do not prove improved customer retention.

## Evidence and follow-up

The student supplied terminal outputs and browser screenshots.
This report was prepared with AI assistance from that evidence.

Screenshots supplied in the conversation are not claimed to have been
committed to the repository.

Before closing #30:
- Update the setup instructions.
- Commit and push the documentation.
- Review the acceptance criteria against the recorded evidence.

The final delivery revision will be selected later.