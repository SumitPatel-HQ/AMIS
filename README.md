<div align="center">

![AMIS — Adaptive Mission Planning Simulator](frontend/public/Assets/AMIS-Orbital-Planning-Banner.png)

# AMIS · Adaptive Mission Planning Simulator

**Plan → Disrupt → Replan → Explain**

[![Python 3.11+](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)](pyproject.toml)
[![React 19](https://img.shields.io/badge/React-19-149ECA?logo=react&logoColor=white)](frontend/package.json)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6?logo=typescript&logoColor=white)](frontend/package.json)
[![OR-Tools CP-SAT](https://img.shields.io/badge/OR--Tools-CP--SAT-4285F4)](amis/planning/cp_sat.py)
[![License AGPLv3](https://img.shields.io/badge/License-AGPLv3-blue)](LICENSE)

[Features](#features) · [How it works](#how-it-works) · [API and Configuration](#api-and-configuration) · [Quick start](#quick-start)

</div>

## Overview

AMIS simulates how Earth observation satellites plan their work and respond when conditions change. It schedules observation requests around target visibility, deadlines, battery levels, storage space, and satellite availability.

You can run a scenario, add an event such as cloud cover or an urgent request, and see how the plan changes. Each change comes with a recorded reason. The project has a Python API, a React dashboard, and command-line examples for testing simulated missions.

## Features

- Choose between a priority-based greedy planner and OR-Tools CP-SAT, with an optional policy to balance service between requesters.
- Model target visibility, battery use, storage, satellite turns, sunlight recharge, and ground-station contacts.
- Add cloud cover, battery drops, urgent requests, or outages. A request can also be fulfilled using existing imagery.
- Replan future work while keeping actions that have already started. Compare the plans and read the reasons for changes.
- View satellite tracks, requests, schedules, and resource use in the dashboard.
- Run the included earthquake, flood, conjunction, and imagery examples offline without API keys.

## How it works

1. Load an example or create a scenario with satellites, observation requests, starting resources, and a time range.
2. Generate the time windows when each target can be observed. AMIS can calculate these from stored orbital data or use synthetic windows.
3. Choose a planner and generate the first plan.
4. Advance the simulation clock and add an event. Check which actions it affects before choosing to replan.
5. Replan the remaining work, then compare the schedules and explanations. Actions that have already started stay fixed.

The dashboard includes a feasibility check for finding suitable observation windows. Scheduling still depends on the resources and other requests in the plan.

### Planners and constraints

- Greedy schedules higher-priority requests first.
- CP-SAT searches for the combination of requests with the highest total priority. It has a limited search budget and can fall back to the greedy plan.
- The fairness option balances service between requesters once CP-SAT has proven the highest total priority. It requires at least two identified requesters.

Both planners work within the scenario's visibility windows, deadlines, battery and storage limits, and satellite availability. The model also allows time for turns between targets, adds battery charge in sunlight, and frees storage when data is sent to a ground station.

### Bundled replays

The replay scripts load an example, apply its saved events, and show the effect on the plan. They use data included in the repository and run offline. After installing the backend, run them from the repository root.

```sh
python scripts/run_usgs_vanuatu_replay.py --replan   # Earthquake emergency request
python scripts/run_cems_crete_replay.py --replan     # Flood-response request
python scripts/run_socrates_replay.py --replan       # Satellite unavailability
python scripts/run_archive_athens_replay.py --replan # Fulfillment using existing imagery
```

Use `--replan` to update the plan after the event. Leave it out to see the event's impact on the existing plan.

These scenarios use archived records with simulated mission settings. SOCRATES records determine a period of satellite unavailability. The imagery example checks catalogue records against the request's requirements.

## API and configuration

The API provides the same planning and simulation operations used by the dashboard, including scenario creation, events, replanning, and plan comparisons.

Start the backend, then open the [API docs](http://localhost:8000/docs) to browse endpoints and try requests.

### Environment variables

You can run locally with the defaults. Set these variables to use a database or change which server the frontend connects to.

| Variable | What it controls |
| --- | --- |
| `AMIS_DATABASE_URL` | Database connection. Leave unset to store state in memory. |
| `AMIS_CORS_ALLOWED_ORIGINS` | Browser addresses allowed to call the API. By default, local development addresses are allowed. |
| `VITE_AMIS_API_URL` | API address used by the dashboard. Defaults to the dashboard's hostname on port 8000. |
| `AMIS_API_URL` | API address used to generate frontend types. Defaults to `http://127.0.0.1:8000`. |

Set frontend variables before starting Vite or building the dashboard. For database setup and migrations, see [run.md](run.md#3-use-postgresql-with-the-local-backend).

## Quick start

Install Python 3.11+ and Node.js 24.x with npm before starting.

Clone the repository and open its folder.

```sh
git clone https://github.com/SumitPatel-HQ/AMP.git
cd AMP
```

In PowerShell, create a virtual environment, install the backend, and start it.

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -e .
python -m uvicorn amis.main:app --reload --port 8000
```

Open a second terminal in the repository root and start the frontend.

```sh
cd frontend
npm install
npm run dev
```

Open the dashboard at <http://localhost:5173> and API docs at <http://localhost:8000/docs>.

With `AMIS_DATABASE_URL` unset, the backend stores state in memory. Restarting it clears that state.

See [run.md](run.md) for macOS / Linux setup, Docker, PostgreSQL, and migrations.

Test and evaluation commands are in [run.md](run.md#tests-and-evaluation).


## Project structure

```text
AMP/
├── amis/
│   ├── data/
│   ├── domain/
│   ├── planning/
│   ├── orbital/
│   ├── windows/
│   ├── constraints/
│   ├── db/
│   ├── api.py
│   ├── main.py
│   └── session.py
├── frontend/
│   ├── src/
│   ├── scripts/
│   └── package.json
├── migrations/
├── public/
├── scripts/
├── tests/
├── .doc/
├── docker-compose.yml
├── Dockerfile
├── pyproject.toml
├── LICENSE
├── README.md
└── run.md
```


## License

Licensed under [GNU AGPLv3 only](LICENSE) (`AGPL-3.0-only`). Third-party dependencies and external data retain their own licenses and terms.

## Acknowledgements

See [third-party and data notices](.doc/reference/THIRD_PARTY_NOTICES.md) for source credits and attribution details.

