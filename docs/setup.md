# Local setup, testing and shutdown

## Scope and prerequisites

StreamRetain is an educational application using synthetic observations.
It runs locally with Angular, FastAPI and PostgreSQL.

The delivered workflow supports CLI CSV import, monthly indicators,
subscription-plan comparisons, transparent suggestions, and saved
retention actions with status updates.

Prerequisites for the Windows PowerShell instructions below:

- Git.
- Python 3.12.
- Node.js 24 and npm.
- Docker Desktop running with Linux containers.
- Available local ports 5433, 8000 and 4200.

Run commands one block at a time. Stop and inspect any error before
continuing.

The commands below use the standard local configuration. The separate
Sprint 5 verification used ports 5434, 8001 and 4201; its results are
recorded in [fresh-setup-verification.md](fresh-setup-verification.md).

## 1. Get the project

For a first installation, clone the repository into an unused directory:

```powershell
git clone https://github.com/KAMATE12/RtreamRetain.git
Set-Location RtreamRetain
```

If the repository already exists, open PowerShell at its root instead.
Do not overwrite an existing checkout or database.

Record the revision being installed:

```powershell
git rev-parse HEAD
```

## 2. Configure the local database

From the repository root:

```powershell
if (-not (Test-Path .env)) {
    Copy-Item .env.example .env
}
notepad .env
```

For a new installation, replace the example password in both
POSTGRES_PASSWORD and DATABASE_URL with the same local alphanumeric
password.

The database name and user in DATABASE_URL must match POSTGRES_DB and
POSTGRES_USER.

When FastAPI runs directly on Windows, DATABASE_URL must use:

- Host: 127.0.0.1.
- Port: 5433.
- Driver prefix: postgresql+psycopg://.

The `.env` file is local and ignored by Git. Do not publish its contents.

Existing process environment variables can override values loaded from
`.env`. Check for an unintended DATABASE_URL when diagnosing a connection
to the wrong database, without publishing credentials.

Changing POSTGRES_USER, POSTGRES_PASSWORD or POSTGRES_DB does not
reconfigure a database already initialized in an existing Docker volume.
Keep the matching configuration for existing data.

## 3. Install dependencies

From the repository root, create the Python environment on first setup:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r backend/requirements.txt
.\.venv\Scripts\python.exe -m pip check
```

The explicit Python executable avoids needing to activate the environment.

Install frontend dependencies:

```powershell
Set-Location frontend
npm.cmd ci
Set-Location ..
```

`npm ci` installs dependencies using package-lock.json.

On Windows, `npm.cmd` avoids execution-policy errors involving npm.ps1.
No PowerShell execution-policy change is required.

## 4. Start PostgreSQL and initialize tables

From the repository root:

```powershell
docker compose up -d --wait --wait-timeout 90 db
docker compose ps
```

The database should be healthy.

Compose publishes PostgreSQL at 127.0.0.1:5433 on the host.
The database listens on port 5432 inside the container.

The named volume preserves database files across container restarts.

Initialize application tables:

```powershell
Set-Location backend
..\.venv\Scripts\python.exe -m app.init_db
Set-Location ..
```

The initializer creates missing tables:

- customer.
- customer_month.
- retention_action.

It does not delete existing records. It is not a schema migration system
and does not automatically upgrade existing table definitions.

If port 5433 is occupied, choose another available host port and update
both the Compose host-port mapping and DATABASE_URL. Keep the container
port at 5432.

## 5. Validate and import synthetic observations

A newly initialized database is empty. The interface can display that
empty state before any import.

From the repository root:

```powershell
Set-Location backend
```

Validate both provided CSV files before importing:

```powershell
..\.venv\Scripts\python.exe -m app.csv_validation ../data/synthetic_customer_month_2026-09.csv
..\.venv\Scripts\python.exe -m app.csv_validation ../data/historical_customer_month_2026-08.csv
```

Validation does not write to the database. Continue only if both
validations succeed.

Import the files:

```powershell
..\.venv\Scripts\python.exe -m app.csv_import ../data/synthetic_customer_month_2026-09.csv
..\.venv\Scripts\python.exe -m app.csv_import ../data/historical_customer_month_2026-08.csv
Set-Location ..
```

On an empty database, the expected inserted observation counts are
100 for September and 10 for August.

An identical reimport reports unchanged observations. Conflicting
observations are rejected rather than silently replacing existing data.

The delivered import interface is the CLI. Angular CSV upload is not
implemented.

## 6. Start FastAPI — terminal 1

Open PowerShell at the repository root:

```powershell
Set-Location backend
..\.venv\Scripts\python.exe -m uvicorn app.main:app --host 127.0.0.1 --port 8000
```

Keep this terminal open.

`app.main:app` selects the FastAPI application in backend/app/main.py.

For development, the optional `--reload` flag restarts the server after
source changes.

Available URLs:

- http://127.0.0.1:8000/api/health
- http://127.0.0.1:8000/api/readiness
- http://127.0.0.1:8000/docs

The health route checks the API process.
The readiness route checks database connectivity.
HTTP 503 from readiness means the database connection is not ready.

Restart FastAPI after changing its local configuration.

## 7. Start Angular — terminal 2

Open another PowerShell terminal at the repository root:

```powershell
Set-Location frontend
npm.cmd start
```

Keep this terminal open.

Open http://127.0.0.1:4200 in the browser.

The start script uses the frontend proxy to forward API requests to
FastAPI on port 8000.

## 8. Check the main workflow

With the provided CSV files imported, verify:

| Month | Plan | Cohort | Cancellation requests | Rate | Average hours |
| --- | --- | --- | --- | --- | --- |
| 2026-09 | All plans | 100 | 19 | 19% | 57.14 |
| 2026-08 | All plans | 10 | 2 | 20% | 18 |
| 2026-08 | Standard | 4 | 0 | 0% | 20 |
| 2026-08 | Premium | 2 | 1 | 50% | 30 |

Then:

1. Select September and inspect a suggestion.
2. Read its rule, rationale and limitations.
3. Open the action form and review its original context.
4. Explicitly save the proposal.
5. Find the action in the saved-action list.
6. Change Proposed to In Progress.
7. Refresh the page and verify that the status remains.
8. Change the dashboard month and verify that the saved action retains
   its original month and plan.

Allowed status transitions:

- Proposed to In Progress or Dismissed.
- In Progress to Completed or Dismissed.
- Completed and Dismissed are terminal states.

Saving an action does not execute a customer intervention.
Completed means the follow-up workflow was completed; it does not prove
improved customer retention.

## 9. Run automated checks — terminal 3

### Backend tests without PostgreSQL integration

From the repository root, in a terminal where STREAMRETAIN_DB_TESTS
is not enabled:

```powershell
Set-Location backend
..\.venv\Scripts\python.exe -m pytest -ra
Set-Location ..
```

Database-gated tests are skipped unless STREAMRETAIN_DB_TESTS is set to 1.
A passing run with skipped database tests does not establish PostgreSQL
integration success.

### Backend tests with PostgreSQL integration

Use a dedicated development or verification database with the intended
DATABASE_URL. Start PostgreSQL and initialize tables first.

From the repository root:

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

### Frontend tests and production build

From the repository root:

```powershell
Set-Location frontend
npm.cmd test -- --watch=false
npm.cmd run build
Set-Location ..
```

The production output is written under frontend/dist/frontend.

These frontend tests are component/service tests. Manual browser and
restart checks are separate verification activities.

Historical results and exact tested revisions are recorded in
[fresh-setup-verification.md](fresh-setup-verification.md).
Future changes may alter the number of tests.

## 10. Stop and restart

Stop Angular and FastAPI with Ctrl+C in their respective terminals.

From the repository root, stop PostgreSQL while keeping its data:

```powershell
docker compose stop db
docker compose ps -a
```

Restart the existing database:

```powershell
docker compose up -d --wait --wait-timeout 90 db
```

Then start FastAPI and Angular using sections 6 and 7.

Do not use `docker compose down -v` when preserving observations and
saved actions: that option removes the database volume.

Normal restart does not require CSV reimport or action recreation.

## Troubleshooting

### Database unavailable

Check that Docker Desktop is running and the database is healthy.
Verify the database host, port and matching credentials.
Restart FastAPI after configuration changes.

### Dashboard or saved actions cannot load

Check that FastAPI is running and the frontend proxy targets the correct
API port. After recovery, use Try again or Refresh saved actions.

### No observation months

A new database may be empty. Validate and import the provided synthetic
CSV files into the intended database.

### Port already in use

Do not stop unrelated services blindly. Select an available port and
update the corresponding database URL or frontend proxy configuration.

### Backend deprecation warning

The recorded test runs emitted a Starlette TestClient/httpx deprecation
warning. Tests passed, but the warning remains a maintenance item.

## CI and verification boundaries

GitHub Actions is configured in .github/workflows/checks.yml.

Since commit 1904d25, it:

- Starts a temporary PostgreSQL 17 service.
- Installs backend dependencies and checks dependency consistency.
- Initializes application tables.
- Enables PostgreSQL integration tests and runs the backend suite.
- Installs frontend dependencies.
- Runs frontend tests and the production build.

CI does not replace manual browser or local restart verification.

The separate fresh installation was checked on Windows 10.
macOS and Linux require adapted shell commands and virtual-environment
paths; those platforms were not manually verified in this task.

## Known product limitations

- All observations are synthetic.
- Suggestions are transparent proposals, not proven retention solutions.
- Activity-based filtering/comparisons remain an unfinished E3 requirement.
- Angular CSV upload is unimplemented.
- Public application hosting is not provided by this local setup.
- A downloadable demonstration video is not an application deployment.

See [fresh-setup-verification.md](fresh-setup-verification.md) and
[final-verification.md](final-verification.md) for recorded evidence.