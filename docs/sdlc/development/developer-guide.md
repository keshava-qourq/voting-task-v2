# Developer Guide

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start status -->
_Up to date._
<!-- sdlc:auto:end status -->

<!-- sdlc:auto:start source -->
Generated from commit `87419d9` · model `auto`
<!-- sdlc:auto:end source -->

<!-- sdlc:auto:start overview -->
Voting task V2 is a monorepo for "Circle", a simple social media app (profiles, posts, likes, comments, follow/unfollow, a feed of followed users' posts). It has two apps. `frontend/` is a Vite + React 19 + TypeScript SPA with Tailwind, React Router and an openapi-fetch client generated from the backend's OpenAPI document. Per its README, its screens still run on seeded sample data. `backend/` is a FastAPI service using SQLAlchemy 2, Alembic migrations (run automatically on startup), and bcrypt/PyJWT auth. It uses SQLite by default and PostgreSQL via `DATABASE_URL`. The routes extracted so far are `GET /health`, `POST /auth/login` and `GET /auth/me`. The data model currently has only a `users` table. Backend tests use pytest and frontend tests use Vitest and Playwright.
<!-- sdlc:auto:end overview -->

<!-- sdlc:auto:start prerequisites -->
- Node.js and npm (React 19, Vite 6, Vitest 2 and Playwright 1.65 are used; the manifests do not pin a Node version)
- Python 3.12 (the backend Dockerfile uses python:3.12-slim)
- pip, and optionally a virtualenv at backend/.venv (the Playwright config and `npm run gen:api` default to .venv/bin/python)
- Docker with Compose (optional; docker-compose.yml provides PostgreSQL 16 for running the backend tests against PostgreSQL)
<!-- sdlc:auto:end prerequisites -->

<!-- sdlc:auto:start setup -->
1. cd backend && python -m venv .venv && source .venv/bin/activate
2. pip install -r requirements.txt
3. cd ../frontend && npm install
4. (Optional, for e2e tests) npm run test:e2e:install
5. (Optional, for PostgreSQL) From the repository root run: docker compose up -d db. Then set DATABASE_URL to a postgresql+psycopg:// URL that uses the credentials defined in docker-compose.yml, for example postgresql+psycopg://<db-user>:<database-password>@localhost:5432/<db-name>. If DATABASE_URL is unset, the backend uses a local SQLite file (./app.db).
6. See .env.example and TESTING.md at the repository root for further configuration; their contents were not included in the files reviewed.
<!-- sdlc:auto:end setup -->

<!-- sdlc:auto:start run -->
| Name | Command | Description |
|---|---|---|
| backend dev | `cd backend && uvicorn app.main:app --reload` | Starts the FastAPI API on port 8000. On startup it runs `alembic upgrade head` and seeds the first users. |
| frontend dev | `cd frontend && npm run dev` | Starts the Vite dev server. The API base URL defaults to http://localhost:8000 unless VITE_API_BASE_URL is set. |
| frontend build | `cd frontend && npm run build` | Bundles the app with Vite. It does not typecheck. |
| frontend preview | `cd frontend && npm run preview` | Serves the production build locally. |
| typecheck | `cd frontend && npm run typecheck` | Runs tsc --noEmit. |
| frontend lint | `cd frontend && npm run lint` | Runs ESLint over the frontend. `npm run lint:fix` applies the fixes it can. |
| frontend format | `cd frontend && npm run format` | Runs Prettier --write. `npm run format:check` only checks. |
| gen:api | `cd frontend && npm run gen:api` | Exports the backend OpenAPI document to src/api/openapi.json, then regenerates src/api/schema.ts with openapi-typescript. Uses backend/.venv/bin/python unless PYTHON is set. |
| backend lint | `cd backend && ruff check .` | Lints the backend with ruff. |
| backend format | `cd backend && ruff format .` | Formats the backend with ruff. |
| database | `docker compose up -d db` | Starts PostgreSQL 16 on port 5432 with a healthcheck. |
| backend image | `cd backend && docker build -t voting-task-backend .` | Builds the backend container image. It runs uvicorn on port 8000 as a non-root user, with a /health healthcheck. |
<!-- sdlc:auto:end run -->

<!-- sdlc:auto:start structure -->
| Path | Purpose |
|---|---|
| `.devcontainer/` | Dev container configuration. |
| `.quorq/` | Quorq platform metadata (handoff.json). |
| `backend/app/` | FastAPI application: main.py (app, CORS, lifespan, /health), auth.py (login and me endpoints), database.py (engine, session, get_db), models.py, schemas.py, api_model.py (camelCase base model), seed.py, and routers/ (currently empty). |
| `backend/alembic/` | Alembic environment and migrations (versions/0001_initial.py). The app applies them at startup. |
| `backend/scripts/` | Helper scripts: export_openapi.py (used by gen:api) and smoke.py. |
| `backend/tests/` | pytest suites: integration/ (test_auth.py, test_health.py) and unit/ (currently only __init__.py), plus conftest.py. |
| `frontend/src/` | React source: main.tsx entry, api/ (generated openapi-fetch client and schema), lib/ (api config and session token helpers, UI components, icons, navigation), index.css, test-setup.ts. |
| `frontend/e2e/` | Playwright acceptance tests, with shared helpers in support/. |
| `docker-compose.yml` | Local PostgreSQL 16 service for development and testing. |
| `sonar-project.properties` | SonarQube analysis configuration. |
<!-- sdlc:auto:end structure -->

<!-- sdlc:auto:start conventions -->
- Pydantic models inherit from ApiModel (backend/app/api_model.py), so JSON uses camelCase field names.
- The database schema comes only from Alembic migrations, never from create_all. Add a new migration under backend/alembic/versions/ for every model change.
- The database and seed run in the FastAPI lifespan, not at import time, so importing the app opens no connection and tests can override get_db.
- Database sessions are request-scoped through the get_db dependency in app/database.py.
- The frontend calls the API only through the generated client in src/api/client.ts. Regenerate the client with `npm run gen:api` after backend API changes; do not use raw fetch.
- The session token is stored in localStorage under `session_token` via the helpers in src/lib/api.ts and is sent as the bearer on API calls.
- The `@` alias resolves to frontend/src (vite.config.ts and tsconfig.json).
- Frontend code is formatted with Prettier and linted with ESLint. Backend code is linted and formatted with ruff (config in backend/ruff.toml).
- A test for test case TC-102 includes `tc102` in its name. Test runs write JUnit XML to reports/junit/ (see TESTING.md).
- CORS allows http://localhost:5173 and http://127.0.0.1:5173 by default. Set the comma-separated ALLOWED_ORIGINS to override.
<!-- sdlc:auto:end conventions -->

<!-- sdlc:auto:start testing -->
| Name | Command | Description |
|---|---|---|
| backend tests | `cd backend && pytest` | Runs tests/ and writes a JUnit report to reports/junit/pytest.xml. database.py says the tests need PostgreSQL (tests/conftest.py), so start the db service and point DATABASE_URL at it first; see TESTING.md. |
| frontend unit tests | `cd frontend && npm test` | Runs Vitest (jsdom) over src/**/*.{test,spec}.{ts,tsx} and writes a JUnit report to reports/junit/vitest.xml. |
| e2e | `cd frontend && npm run test:e2e` | Runs Playwright specs from e2e/. Without E2E_BASE_URL it starts the backend from backend/.venv on port 8000 and builds and serves the frontend on port 4173. With E2E_BASE_URL set it runs against that deployed URL. |
| e2e browser install | `cd frontend && npm run test:e2e:install` | Installs the Chromium browser Playwright needs. |
<!-- sdlc:auto:end testing -->

<!-- sdlc:auto:start troubleshooting -->
| Problem | Solution |
|---|---|
| Backend tests fail on connection or database errors. | database.py states the tests need PostgreSQL. Run `docker compose up -d db`, set DATABASE_URL to a postgresql+psycopg:// URL using the credentials from docker-compose.yml, and see TESTING.md. |
| Backend fails at startup with 'alembic.ini is missing beside app/'. | Restore backend/alembic.ini and backend/alembic/. Run uvicorn from the backend/ directory, and make sure the Docker image copies both. |
| Playwright's backend web server fails to start (.venv/bin/python not found). | Create backend/.venv and run `pip install -r requirements.txt` in it, or set E2E_BASE_URL to run against an already deployed app. |
| Browser API calls are blocked by CORS. | Run the frontend on port 5173 (the default dev origins) or set ALLOWED_ORIGINS to the frontend's real origin. |
| `npm run build` succeeds but `npm run typecheck` reports errors. | This is expected: the build does not typecheck. Fix the reported type errors, typically untyped useState({}) values read for named fields. |
| The frontend calls the wrong API host. | Set VITE_API_BASE_URL at build or dev time. It defaults to http://localhost:8000. |
| The READMEs reference files such as src/App.tsx, src/screens/ and src/lib/brand.ts that are not in the reviewed file tree, and the root README says the backend has only a health check although auth routes exist. | Treat the READMEs as partly out of date and verify against the actual repository contents. The frontend entry point imports `@/App`, so make sure that file exists. |
<!-- sdlc:auto:end troubleshooting -->
