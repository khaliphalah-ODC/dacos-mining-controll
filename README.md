# DACOS Mine Control

Vue 3, Tailwind CSS, and JavaScript frontend; Express, PostgreSQL/Prisma, and
Socket.IO backend. Implements phases 1–3 of `dacos.md`, plus extraction of the
three additional UI exports explicitly requested by the project owner.
JavaScript is used instead of the reference document's TypeScript preference.

## What this app is today

DACOS is a browser-based mine operations dashboard and supervised pilot
prototype. It combines a Vue 3 frontend, an Express API, PostgreSQL persistence,
Socket.IO live updates, and a fictional telemetry simulator. It also has
authenticated user accounts, role-based screens, worker and zone management,
QR worker applications, device inventory/pairing, incidents, history, and
hardware telemetry ingestion. Readings and operations data can be marked as
simulated or hardware-sourced.

The application is **not a certified mine safety system**. Do not use it for
real emergency dispatch or as proof of worker location, identity, health,
environmental safety, or equipment status. The dashboard can display real
hardware packets for supported metrics, but physical sensor integration and
site qualification remain separate work. See the detailed [project guide](docs/PROJECT_GUIDE.md),
[management guide](docs/SECURITY_AND_MANAGEMENT.md), and
[deployment guide](docs/DEPLOYMENT_NETLIFY_RAILWAY_NEON.md).

## Organization and full explanation

- `frontend/`: Vue screens, components, state, styles, assets, visual references and browser checks.
- `backend/`: Express API, simulator, realtime events, PostgreSQL persistence, migrations and server tests.
- `shared/`: runtime telemetry contracts used by both workspaces.
- `scripts/`: root launcher and local npm wrapper.

Read [the complete project guide](docs/PROJECT_GUIDE.md) for the architecture,
data flow, every application/configuration file, main functions, database models,
Vue syntax, test behavior and generated-file explanations. One root lockfile
manages all three npm workspaces; install dependencies from the root.

## Start the complete application

Use the installed Node.js 22 runtime through the project wrapper:

```sh
./scripts/npm run dev
```

This starts a project-local **PostgreSQL server** on `127.0.0.1:55432`, applies
tracked migrations, seeds fictional data, starts the API on `127.0.0.1:3001`,
and serves Vue at **http://127.0.0.1:5173**. PostgreSQL data and a generated local
password are stored under ignored `.data/`. No system PostgreSQL, Docker, or
sudo setup is required. Ctrl+C stops the owned processes. If 5173 is occupied:

```sh
FRONTEND_PORT=5174 ./scripts/npm run dev
```

With Node.js 22.16+ installed globally, standard `npm` commands also work.
The system's Node.js 18 is too old for this toolchain; use `./scripts/npm`.

## Main screens and workflows

- **Overview / Control Room** (`/overview`, `/control-room`): current dashboard
  summaries and operational status. Demo-mode fixture readings are labelled.
- **Live Workers / Worker Detail** (`/workers`, `/workers/:id`): worker summaries,
  source-labelled readings, and device information when available.
- **Mine Map / Hybrid Tracking** (`/map`, `/tracking`): site diagram and
  available location data. Diagram placement is not a verified physical fix.
- **Environmental** (`/environmental`): environmental readings when supplied;
  missing hardware measurements remain unavailable.
- **Incidents** (`/operations/incidents`): record, acknowledge, assign, internally
  escalate, and resolve incidents with notes. Escalation does not contact responders.
- **History & Reports** (`/history`): stored telemetry/SOS history and CSV exports.
- **Workers** (`/manage/workers`): register/edit workers and zones. A zone needs
  an ID, name, depth, and diagram X/Y coordinates. Worker registration requires
  an existing zone.
- **Applications & QR** (`/manage/worker-applications`): review public QR
  applications. A submitted application is pending; it does not become a worker
  until an authorized supervisor/admin approves it and selects a zone.
- **Devices** (`/manage/devices`): inventory, assignment, pairing credentials,
  and device status. Credentials are sensitive and shown only when issued.
- **Rules** (`/operations/rules`): create and review disabled hardware threshold
  rules. Rules do not run on simulator packets and do not notify responders.
- **Accounts & Audit** (`/manage/users`, ADMIN only): manage app accounts and
  inspect recorded security/management events.
- **My Account / System Health** (`/account`, `/system-health`): own account
  settings and service state.

The public **Worker registration** route (`/worker-register`) is opened by a QR
code generated in Applications & QR. It creates an application, not a login
account or worker record. Supervisors/admins review it, resolve any duplicate
warnings, select a zone, and approve or reject it.

The original exports remain in `frontend/design-reference/`.
Their layout, classes, SVG geometry, and artwork are retained. Environmental
colors are namespaced so that its different palette does not alter other views.
The original logo URL returns HTTP 403; it is retained rather than replaced.
See [the extraction notes](docs/ui-extraction.md) for fidelity boundaries.

## Simulator

The **Demo scenario** selector below each screen supports `normal`, `warning`,
`critical`, `disconnected`, and `stale`. All workers, coordinates, readings,
alerts, and incidents are fictional. Primary readings update every two seconds.
There are 8 workers, 4 zones, 12 devices, and 104 bounded current readings.
Respiration/fatigue are explicitly unavailable. Secondary diagram annotations,
charts, and hardware labels remain static design fixtures, identified by the
status strip. Emergency, SCADA, voice, and dispatch actions are disabled.

The backend generates telemetry through `SimulationAdapter`. Frontend code
consumes validated snapshots; it does not generate substitute readings.
Offline readings retain their last timestamp in the database and render as
unavailable values. Stale readings keep their last values with a stale state.
Socket loss immediately marks the UI offline; missing updates become stale.
Snapshots include session IDs and sequences to reject duplicate/out-of-order
packets. Reconnect delivers a complete authoritative snapshot.

## External PostgreSQL (optional)

Copy `.env.example` to `.env` and set `DATABASE_URL` to an existing development
database. `npm run dev` then uses that database instead of the local cluster.
It applies the DACOS schema and writes fictional seed/current data, so use a
**dedicated database**, not a production database. Do not commit `.env`.

```sh
./scripts/npm run db:generate
./scripts/npm run db:migrate
./scripts/npm run dev:api
./scripts/npm run dev:frontend
```

The separate commands require `DATABASE_URL` (`dev:api` loads `.env`).
`SIMULATION_CONTROLS=false` disables scenario changes. Ports, seed, and tick
interval can be set with `.env` as shown in `.env.example`.

## Checks and production build

```sh
./scripts/npm test
./scripts/npm run build
```

`test:frontend` and `test:backend` run each side separately.
Tests cover deterministic simulation, quality states, unavailable capabilities,
packet ordering, failed persistence, PostgreSQL migrations/storage, REST
validation, origin rejection, Socket.IO events, and reconnection. Integration
tests use a separate local cluster on port 55433 and `.data/test-postgres`;
they never reset the development database. Local sockets must be permitted.

The frontend production build is in `frontend/dist/`. A deployment must proxy `/api`
and `/socket.io` to the API; `vite preview` alone serves the frontend only.
`./scripts/npm run check:browser` checks all routes and widths when the app is
running and Chrome exposes a local debugging endpoint at port 9223. Set
`BASE_URL` if the app uses another port.

## Project layout

- `frontend/src/views/`: exported Vue screens; shared layout remains under `frontend/src/components/`.
- `frontend/src/stores/telemetry.js`: shared Pinia state, quality/freshness and connection lifecycle.
- `frontend/src/services/telemetry.js`: snapshot validation and ordering rules.
- `backend/prisma/`: PostgreSQL schema and initial migration.
- `backend/src/`: Express routes, persistence, simulator adapter, Socket.IO service.
- `backend/tests/`: unit and real PostgreSQL/API/realtime tests.
- `scripts/dev.mjs`, `backend/scripts/database.mjs`: local app/database lifecycle.

Authentication and role-based authorization are implemented for the application.
Physical-device support is limited to the documented packet contract and
supported metrics; it is not proof that a sensor is correctly installed or
calibrated. Verified evacuation routing, certified thresholds, and real emergency
dispatch are not implemented. Thresholds must be validated by qualified site
personnel before any operational use.

## Hosted frontend preview

Preview Site: https://dacos-control-room-preview.khaliphalahb.chatgpt.site

The preview uses an explicit static build mode, with a frozen fictional snapshot
and no API or Socket.IO connection. It uses hash navigation for portable static
hosting; scenario changes remain disabled. The regular build retains the local
backend integration and never substitutes preview data on connection failure.

```sh
./scripts/npm run build:preview
```

`frontend/src/preview/snapshot.json` is the fixed preview fixture.
`.env.static-preview` enables it only for the `static-preview` Vite build mode.
The isolated `.preview-site/` staging folder contains frontend-only deployment
source and its Sites identity; local database files and backend source are excluded.

Device lab: [Wi-Fi phone testing, Worker Detail and BLE gateway](docs/DEVICE_CONNECTIVITY.md).

Authentication and management: [Security and management guide](docs/SECURITY_AND_MANAGEMENT.md).

[JWT, bcrypt and operational foundation](docs/PRODUCTION_FOUNDATION.md): operating modes, rules, relay queue, deployment and recovery.

Control room, incident lifecycle UI, charts, CSV reports and deployment readiness:
[Milestones 6–9](docs/MILESTONES_6_TO_9.md) and
[Netlify/Railway/Neon runbook](docs/DEPLOYMENT_NETLIFY_RAILWAY_NEON.md).
