# Run AMIS

For the shortest setup, see the [README quickstart](README.md#quick-start). This guide covers local development, persistent storage, and database migrations.

## Requirements

- Python 3.11 or newer.
- Node.js 24.x and npm for the frontend. This range satisfies the locked frontend tools.
- Docker Compose for the containerized stack or a containerized PostgreSQL database.

Run commands from the repository root unless a step says to change directories. Install dependencies with internet access first.

## 1. Set up the local backend

Clone the repository, or open a terminal in your existing checkout.

```sh
git clone https://github.com/SumitPatel-HQ/AMP.git
cd AMP
```

Create and activate a virtual environment, then install the backend and test tools.

**Windows PowerShell**

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -e ".[test]"
```

**macOS / Linux**

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e ".[test]"
```

Create the environment once. Activate it again when opening a new backend terminal.

The backend defaults to in-memory storage when `AMIS_DATABASE_URL` is unset. Restarting the backend loses that state. If the variable is already set and you want in-memory storage, clear it in the backend terminal.

**Windows PowerShell**

```powershell
Remove-Item Env:AMIS_DATABASE_URL -ErrorAction SilentlyContinue
```

**macOS / Linux**

```sh
unset AMIS_DATABASE_URL
```

Start the backend with the virtual environment active.

```sh
python -m uvicorn amis.main:app --reload --port 8000
```

API documentation is available at <http://localhost:8000/docs>. Keep this terminal running.

## 2. Start the frontend

Open a second terminal at the repository root.

```sh
cd frontend
npm ci
npm run dev
```

Open <http://localhost:5173>, or the address Vite prints if that port is occupied. Keep this terminal running too. Stop either development server with `Ctrl+C` in its terminal.

Before development startup and a normal build, the frontend attempts to regenerate `frontend/src/api/schema.ts`. It queries the API at `http://127.0.0.1:8000`, then falls back to importing the local Python app using the root `.venv` when available. If both attempts fail, it keeps the existing schema when present. Starting the backend first lets the generator use the running API.

The dashboard defaults to an API on the dashboard hostname at port 8000. Set `VITE_AMIS_API_URL` before starting Vite or building to use another API address. Set `AMIS_API_URL` to change the API address used for schema generation. See [API configuration](README.md#environment-variables).

## 3. Use PostgreSQL with the local backend

Complete the virtual-environment setup in step 1 first. Stop a running local backend before switching its storage configuration.

Start the database from the repository root.

```sh
docker compose up -d db
```

The Compose database uses host `localhost`, port `5432`, database `amis`, username `amis`, and password `amis` for local development. Wait until `docker compose ps db` reports a healthy database.

Alternatively, create the database and user in your own PostgreSQL instance using an account with permission to create them.

```sql
CREATE USER amis WITH PASSWORD 'amis';
CREATE DATABASE amis OWNER amis;
```

With the virtual environment active, install the PostgreSQL driver.

```sh
python -m pip install -e ".[postgres]"
```

Set the connection URL in the same terminal that will run migrations and the backend.

**Windows PowerShell**

```powershell
$env:AMIS_DATABASE_URL = "postgresql+psycopg2://amis:amis@localhost:5432/amis"
```

**macOS / Linux**

```sh
export AMIS_DATABASE_URL="postgresql+psycopg2://amis:amis@localhost:5432/amis"
```

Apply migrations, then start the backend.

```sh
alembic upgrade head
python -m uvicorn amis.main:app --reload --port 8000
```

Start the frontend as described in step 2. Reapply `alembic upgrade head` after pulling changes that introduce migrations. PostgreSQL data persists in the Compose volume `amis-postgres-data`.

### Migration commands

Run these from the repository root with the virtual environment active and `AMIS_DATABASE_URL` set to the intended database.

```sh
# Inspect the current database revision
alembic current

# Apply pending migrations
alembic upgrade head

# Inspect migration history
alembic history
```

When developing a database schema change, generate a candidate migration and review it before applying it.

```sh
alembic revision --autogenerate -m "describe the schema change"
```

To intentionally roll back one revision, inspect its downgrade operation first because it may remove data.

```sh
alembic downgrade -1
```

## 4. Run the full stack with Docker Compose

From the repository root, start the containerized stack.

```sh
docker compose up --build
```

This starts PostgreSQL, applies Alembic migrations, starts the API, and serves the built frontend through Nginx. Ports 5432, 8000, and 8080 must be available, so stop conflicting local services before starting this mode.

- Dashboard at <http://localhost:8080>.
- API documentation at <http://localhost:8000/docs>.
- PostgreSQL at `localhost:5432` with the local credentials listed above.

Stop the stack from another terminal at the repository root.

```sh
docker compose down
```

The database volume is retained by this command.

## Tests and evaluation

Run backend checks from the repository root with the virtual environment active:

```sh
python -m pytest tests -q
python -m amis.evaluation.runner
```

The evaluation runner blocks outbound socket connections while executing its cases and planner comparison. It writes `evaluation-report.json` in the current directory, replacing any previous report. It checks four gates:

- No constraint violations in final case plans.
- Frozen actions remain identical across replanning.
- Replaying a case reproduces the same plan fingerprint.
- Independent baseline runs produce the same plan fingerprint.

The fingerprint excludes wall-clock planning time and creation timestamps; these checks do not establish byte-identical JSON output or reproducibility for every possible scenario.

Verification on **2026-12-11**: the backend suite passed **706 tests**; all **14 evaluation cases** and all four gates passed.

Frontend checks:

```sh
npm --prefix frontend test
npm --prefix frontend run lint
npm --prefix frontend run build:bundle
```

`build:bundle` type-checks and builds using the existing generated API schema. Use `npm --prefix frontend run build` to attempt schema regeneration first.

Verification on **2026-12-11**: the frontend build succeeded, and lint completed with three warnings. Frontend tests reported **204 passed and 50 failed** across 28 test files. The frontend test suite is currently failing.

An additional backend type check is available:

```sh
python -m mypy amis
```

This check currently fails: verification on 2026-12-11 reported 44 errors in 13 files, including missing third-party type information and project typing errors. Passing runtime tests does not imply a clean type check.

The Docker Compose configuration and migration startup command were checked against the repository files; the containerized stack and a live PostgreSQL deployment were not exercised in this verification.
