# StreamRetain

Inspect monthly cancellation patterns in synthetic streaming data and
organise proposed retention actions.

**Student:** Emmanuel Kamate
**Group:** M80-103CB-26
**Course:** Agile Development Methodologies

StreamRetain is an educational project inspired by IVI.
It is not an official IVI product. All customer observations are synthetic.

## Delivery status

Sprint 4 delivered transparent suggestions, saved retention actions,
status updates, interface improvements and historical-month verification.

Sprint 5 focuses on integrated verification, reproducible local setup,
delivery documentation, reading, the final demonstration and reflection.

The delivered functionality is described below. The entire originally
planned MVP is not claimed complete: activity-based filtering and
comparisons remain an unfinished E3 requirement.

- [Project board](https://github.com/users/KAMATE12/projects/3)
- [Product backlog](docs/product-backlog.md)
- [Sprint 5 plan](docs/sprint-5-plan.md)
- [Setup and troubleshooting](docs/setup.md)
- [Integrated verification](docs/final-verification.md)
- [Fresh installation and CI evidence](docs/fresh-setup-verification.md)

## Implemented functionality

### Synthetic data and CLI import

- Reproducible generation of synthetic customer-month observations.
- CSV structure, field-value and duplicate validation.
- Whole-file rejection when validation errors are detected.
- PostgreSQL customer, customer-month and retention-action tables.
- Transactional CSV import.
- Identical existing observations left unchanged.
- Conflicting observations rejected without a partial import.
- Imported observations preserved after PostgreSQL restart.

CSV import is performed through the command line.
There is no Angular CSV-upload interface.

### Monthly dashboard and comparisons

The dashboard displays:

- Beginning-of-month cohort size.
- Customers who requested cancellation during the selected month.
- Monthly cancellation-request rate.
- Average viewing hours per cohort customer.

Users select an available observation month and either all plans,
Basic, Standard or Premium.

The subscription-plan comparison table shows cohort sizes,
cancellation-request counts and rates for the selected scope.

Summary indicators and comparisons use the same month and plan filters.
The latest available month is the initial display selection, not proof
that the observation period is complete.

Both August and September 2026 were verified in the browser.

### Transparent suggestions and saved actions

Suggestions expose their rule, version, rationale and limitations.

The manager reviews a suggestion and explicitly decides whether to
save an action. Saving does not execute a customer intervention.

Saved actions retain their original observation month, plan and rule
context independently of the current dashboard filters.

Allowed status transitions:

| Current status | Allowed next statuses |
| --- | --- |
| Proposed | In Progress, Dismissed |
| In Progress | Completed, Dismissed |
| Completed | None |
| Dismissed | None |

Saved actions and status updates persist after page refresh and the
recorded application/database restart checks.

Completed records finished follow-up work. It does not prove that
customer retention improved.

See [suggestion rules](docs/retention-suggestion-rules.md) and
[retention actions](docs/retention-actions.md).

### Interface feedback

The interface includes loading, empty-data and error messages,
retry controls, form validation and status-update feedback.

Technical connection checks are available in a secondary panel.
Recorded interface checks include narrow-screen and zoom scenarios.

See [Sprint 4 UI verification](docs/sprint-4-ui-verification.md).

## Data definitions and interpretation

Each observation represents one customer in one month.
The same customer may appear in multiple months.

The cohort is assumed to contain customers active at the beginning
of the observation month, including customers who requested cancellation
during that month.

The subscription plan represents the beginning-of-month plan.

The cancellation-request rate is:

```text
customers who requested cancellation during the month
----------------------------------------------------- × 100
          beginning-of-month cohort size
```

The overall rate uses combined counts, not an unweighted average
of subscription-plan rates.

Average viewing hours use all customers in the selected cohort.

### Zero versus unavailable data

- A nonempty cohort with no cancellation requests has a rate of 0%.
- An empty cohort has an unavailable rate, represented as null by
  the API and displayed as No data.

Rates and averages are displayed with up to two decimal places.
Group sizes should be considered alongside rates.

### Interpretation limits

Synthetic observations reflect generation assumptions.

A higher observed cancellation-request rate is a reason for investigation.
It does not establish causation or statistical significance.

Suggestions are proposals, not proven solutions.
No actual IVI customer behaviour or real retention effectiveness is claimed.

See [data design](docs/data-design.md) and
[synthetic data generation](docs/synthetic-data-generation.md).

## Stack and repository structure

| Location | Purpose |
| --- | --- |
| frontend/ | Angular 21, TypeScript, dashboard and action interface |
| backend/ | Python 3.12, FastAPI, data processing and tests |
| data/ | Synthetic example CSV files |
| compose.yaml | Local PostgreSQL 17 service |
| docs/ | Setup, definitions, verification and sprint records |
| .github/workflows/checks.yml | Backend/PostgreSQL tests, frontend tests and build |

SQLAlchemy and psycopg provide PostgreSQL access.

## Run locally

Prerequisites:

- Git.
- Python 3.12.
- Node.js 24 and npm.
- Docker Desktop running with Linux containers.

The commands below are for Windows PowerShell.
Run each block separately and stop if a command fails.

For full explanations and troubleshooting, follow
[the setup guide](docs/setup.md).

### 1. Get the project and configure credentials

For a first installation:

```powershell
git clone https://github.com/KAMATE12/RtreamRetain.git
Set-Location RtreamRetain
```

For an existing checkout, open PowerShell at its root instead.

Create the local configuration only if it does not exist:

```powershell
if (-not (Test-Path .env)) {
    Copy-Item .env.example .env
}
notepad .env
```

For a new database, replace the example password in POSTGRES_PASSWORD
and DATABASE_URL with the same local alphanumeric password.

Keep the database name and user consistent across the variables.
Do not commit credentials.

The standard database address is 127.0.0.1:5433.
PostgreSQL inside the container uses port 5432.

Changing credentials in .env does not reconfigure a previously
initialized database volume.

### 2. Install dependencies

From the repository root:

```powershell
if (-not (Test-Path .venv)) {
    py -3.12 -m venv .venv
}
.\.venv\Scripts\python.exe -m pip install -r backend/requirements.txt
.\.venv\Scripts\python.exe -m pip check
npm.cmd --prefix frontend ci
```

### 3. Start PostgreSQL and initialize tables

```powershell
docker compose up -d --wait --wait-timeout 90 db
docker compose ps
```

Continue when PostgreSQL is healthy.

```powershell
Set-Location backend
..\.venv\Scripts\python.exe -m app.init_db
```

The initializer creates missing tables. It does not provide schema
migrations or delete existing observations.

### 4. Validate and import the example data

While still in backend, validate both files:

```powershell
..\.venv\Scripts\python.exe -m app.csv_validation ../data/synthetic_customer_month_2026-09.csv
..\.venv\Scripts\python.exe -m app.csv_validation ../data/historical_customer_month_2026-08.csv
```

Continue only if validation succeeds:

```powershell
..\.venv\Scripts\python.exe -m app.csv_import ../data/synthetic_customer_month_2026-09.csv
..\.venv\Scripts\python.exe -m app.csv_import ../data/historical_customer_month_2026-08.csv
```

On an empty database, the imports insert 100 September observations
and 10 August observations.

Validation itself does not write to PostgreSQL.
An identical reimport leaves existing observations unchanged.

### 5. Start FastAPI

While still in backend:

```powershell
..\.venv\Scripts\python.exe -m uvicorn app.main:app --host 127.0.0.1 --port 8000
```

Leave this terminal running.

### 6. Start Angular

Open another terminal at the repository root:

```powershell
Set-Location frontend
npm.cmd start
```

Leave this terminal running.

- Application: http://127.0.0.1:4200
- API documentation: http://127.0.0.1:8000/docs

The frontend proxy forwards API requests to FastAPI on port 8000.

The application runs locally. No public application hosting is provided
by these instructions.

## Example results

| Month | Plan | Cohort | Cancellation requests | Rate | Average hours |
| --- | --- | --- | --- | --- | --- |
| 2026-09 | All plans | 100 | 19 | 19% | 57.14 |
| 2026-08 | All plans | 10 | 2 | 20% | 18 |
| 2026-08 | Standard | 4 | 0 | 0% | 20 |
| 2026-08 | Premium | 2 | 1 | 50% | 30 |

Example files:

- [September synthetic observations](data/synthetic_customer_month_2026-09.csv)
- [August synthetic observations](data/historical_customer_month_2026-08.csv)

See [historical-month verification](docs/historical-month-verification.md).

## API overview

| Endpoint | Purpose |
| --- | --- |
| GET /api/health | API health |
| GET /api/readiness | Database readiness |
| GET /api/observation-months | Available months |
| GET /api/indicators | Monthly summary indicators |
| GET /api/plan-comparisons | Subscription-plan comparison |
| GET /api/retention-suggestions | Rule-based suggestions |
| GET /api/retention-actions | Saved actions |
| POST /api/retention-actions | Save an action |
| PATCH /api/retention-actions/{action_id}/status | Update action status |

Dashboard endpoints use an observation_month such as 2026-09-01.
The optional plan parameter accepts Basic, Standard or Premium.
Omitting plan selects all represented plans.

Saved-action listing is independent of dashboard filters.

See the running API documentation for request and response schemas.

## Test and build

Open a separate PowerShell terminal at the repository root.

### Backend with PostgreSQL integration

Start PostgreSQL and initialize the application tables first.
Use the intended development or verification database.

```powershell
Set-Location backend
$previousDbTests = $env:STREAMRETAIN_DB_TESTS

try {
    $env:STREAMRETAIN_DB_TESTS = "1"
    ..\.venv\Scripts\python.exe -m pytest -ra

    if ($LASTEXITCODE -ne 0) {
        throw "Backend tests failed."
    }
}
finally {
    if ($null -eq $previousDbTests) {
        Remove-Item Env:\STREAMRETAIN_DB_TESTS -ErrorAction SilentlyContinue
    }
    else {
        $env:STREAMRETAIN_DB_TESTS = $previousDbTests
    }
    Set-Location ..
}
```

Without STREAMRETAIN_DB_TESTS=1, database-gated tests are skipped.
Skipped tests do not establish database integration success.

### Frontend tests and production build

From the repository root:

```powershell
npm.cmd --prefix frontend test -- --watch=false
npm.cmd --prefix frontend run build
```

Build output is under frontend/dist/frontend.

Frontend component/service tests use controlled conditions.
They are not automated browser end-to-end tests against the live stack.

### Recorded verification

| Evidence | Revision | Result |
| --- | --- | --- |
| Fresh Windows setup, backend with PostgreSQL | f87448f | 394 passed, 1 warning; no skipped tests |
| Fresh setup, frontend | f87448f | 79 passed across 4 files; production build passed |
| PostgreSQL-enabled CI run #66 | 1904d25 | 394 backend tests passed; 79 frontend tests passed; build passed |
| Documentation CI run #67 | 5a864ba | Backend and frontend jobs passed |

- [CI run #66](https://github.com/KAMATE12/RtreamRetain/actions/runs/47217663827)
- [CI run #67](https://github.com/KAMATE12/RtreamRetain/actions/runs/47251216282)
- [Fresh setup evidence](docs/fresh-setup-verification.md)
- [Integrated workflow and failure verification](docs/final-verification.md)

These are results for the specified revisions, not guarantees about
future changes.

Since commit 1904d25, GitHub Actions provisions PostgreSQL 17, initializes
tables and enables database integration tests. Earlier CI runs did not
have that coverage.

Manual browser, service-recovery and restart checks remain separate
from automated CI evidence.

The Starlette TestClient/httpx deprecation warning remains a maintenance
item. Passing tests do not mean the warning has been resolved.

## Stop and restart

Stop Angular and FastAPI with Ctrl+C in their terminals.

From the repository root, stop PostgreSQL while preserving its volume:

```powershell
docker compose stop db
```

Restart it with:

```powershell
docker compose up -d --wait --wait-timeout 90 db
```

Then restart FastAPI and Angular using the commands above.

Normal restart does not require reimporting observations or recreating
saved actions.

Do not use docker compose down -v when preserving data:
the -v option removes the database volume.

## Known limitations and unfinished work

- Activity-based filtering and comparisons remain an incomplete
  requirement of E3, epic #11.
- Angular CSV upload is an unimplemented enhancement; import uses the CLI.
- The complete originally planned MVP is not claimed finished.
- No automated browser end-to-end suite is recorded.
- Separate dashboard reads do not guarantee a shared database snapshot
  during concurrent imports.
- Fresh installation was manually verified on one existing Windows
  development machine, not every platform or a clean operating system.
- PostgreSQL uses a version tag rather than a pinned image digest.
- Python requirements do not provide a complete transitive dependency lock.
- Table initialization does not provide schema migrations.
- Dependency and deprecation maintenance remains follow-up work.
- No user research or real-world product effectiveness is claimed.
- Prediction, statistical significance testing and proven retention
  recommendations are not implemented.
- Public application deployment is not delivered.

The Sprint 5 demonstration and one-page Agile reflection have been
submitted. Delivery revision 8e21174 passed the configured backend
and frontend checks in [CI run #70](https://github.com/KAMATE12/RtreamRetain/actions/runs/49057819600).
Final documentation and board reconciliation remain in progress.

## Demonstrations

### Sprint 4 demonstration

[Download the English Sprint 4 demonstration](https://github.com/KAMATE12/RtreamRetain/releases/tag/sprint-4-demo)

Duration: 18 minutes 41 seconds.
The instructor permitted exceeding five minutes for this demonstration.

The author verified download, extraction, playback and audio.
See [the Sprint 4 report](docs/sprint-4-report.md) for submission evidence.

### Earlier demonstrations

- [Sprint 1 demonstration](https://github.com/KAMATE12/RtreamRetain/releases/tag/sprint-1-demo)
- [Sprint 3 demonstration](https://github.com/KAMATE12/RtreamRetain/releases/tag/sprint-3-demo)

The Sprint 2 GitHub Release distribution follow-up remains separate.

### Final semester demonstration

[Download the English Sprint 5 demonstration](https://github.com/KAMATE12/RtreamRetain/releases/tag/sprint-5-demo)

Actual duration: **9 minutes 13 seconds**.

This recording exceeds the instructor's strict 3–5 minute requirement.
The actual duration and an apology were included in the submission
message. No Sprint 5 duration exception or acceptance of this deviation
has been recorded.

On December 13, 2026, the author confirmed access to the release
without signing in, and successful video playback with audio after
download. The published reflection PDF was also checked to contain
one readable page.

The demonstration link and reflection PDF were submitted to the course
chat on December 12, 2026, at 23:54, as reported by the author.

- [Sprint 5 report](docs/sprint-5-report.md)
- [Sprint 5 reading notes](docs/sprint-5-reading-notes.md)
- [Agile reflection — Markdown](docs/final-agile-reflection.md)
- [Agile reflection — one-page PDF](docs/final-agile-reflection.pdf)

A downloadable video is a recorded demonstration, not a public
application deployment.


## Documentation and sprint history

Historical reports describe the work and evidence available at their
respective dates. Their earlier test counts are not current totals.

### Data and behaviour

- [Data design and definitions](docs/data-design.md)
- [Synthetic generation](docs/synthetic-data-generation.md)
- [CSV validation](docs/csv-validation.md)
- [PostgreSQL import history](docs/postgresql-import.md)
- [Current setup and import instructions](docs/setup.md)
- [Dashboard documentation](docs/monthly-indicators-dashboard.md)
- [Suggestion rules](docs/retention-suggestion-rules.md)
- [Retention actions](docs/retention-actions.md)

### Sprint records

- [Sprint 1 review](docs/sprint-1-report.md)
- [Sprint 2 plan](docs/sprint-2-plan.md)
- [Sprint 2 review](docs/sprint-2-report.md)
- [Sprint 2 reading](docs/sprint-2-reading-notes.md)
- [Sprint 3 plan](docs/sprint-3-plan.md)
- [Sprint 3 review](docs/sprint-3-report.md)
- [Sprint 3 reading](docs/sprint-3-reading-notes.md)
- [Sprint 4 plan](docs/sprint-4-plan.md)
- [Sprint 4 review](docs/sprint-4-report.md)
- [Sprint 4 reading](docs/sprint-4-reading-notes.md)
- [Sprint 5 plan](docs/sprint-5-plan.md)

## Application screenshots

These screenshots illustrate the local application using synthetic data.
They complement the recorded verification results.

### September 2026 — All plans

The dashboard displays 100 cohort customers, 19 cancellation requests,
a 19% cancellation-request rate and 57.14 average viewing hours.

![September 2026 dashboard, all plans](docs/screenshots/2026.09_AllPlan.PNG)

### August 2026 — All plans

The historical month displays 10 cohort customers, 2 cancellation
requests, a 20% cancellation-request rate and 18 average viewing hours.

![August 2026 dashboard, all plans](docs/screenshots/2026.08_AllPlan.PNG)

### Saved action — In Progress

The saved-action view displays the proposal, its original context
and its workflow status. In Progress does not establish effectiveness.

![Saved retention action with In Progress status](docs/screenshots/ActionProgress.PNG)