---
plan_id: 001-persistent-tasks-in-postgres-with-a-web
spec: 001-persistent-tasks-in-postgres-with-a-web
feature: Persistent tasks in Postgres with a web UI to view and create them
gitops_app: ika100-demo/taskboard29-gitops
status: completed
repos:
- id: taskboard29-gitops
  shape: gitops-app
  summary: Declare the postgres database, give it to the Task API and wire the web site to the API
  acs:
  - AC-001.1
  - AC-001.3
  - AC-001.5
  order: before-merge
  gitops:
  - resource: postgres
    type: database
  - uses: postgres
    component: taskboard29-api
  - env:
      TASK_API_URL: http://taskboard29-api
    component: taskboard29-web
  depends_on: []
  done: true
- id: taskboard29-api
  shape: service-python
  summary: Keep tasks in Postgres and report the database in readiness
  acs:
  - AC-001.1
  - AC-001.2
  - AC-001.5
  - AC-001.6
  criteria:
  - Given tasks A and then B were created with `POST /tasks`, when every instance of the service is restarted
    against the same database and a client sends `GET /tasks`, then the response is `200` with a JSON
    array that contains A before B, each with the same `id`, `title` and `due_date` the create response
    returned (system AC-001.1) (replaces AC-001.7)
  - Given two instances of the service use the same database, when a task is created with `POST /tasks`
    on one of them, then `GET /tasks` on the other lists it, in creation order, with the same `id`, `title`
    and `due_date` (system AC-001.1)
  - 'Given the database cannot be reached, when a client sends `POST /tasks` with a valid body or `GET
    /tasks`, then the response arrives within 10 seconds with status `503` and the JSON body `{"detail":
    "The task store is unavailable."}`, and once the database is back `GET /tasks` does not list the rejected
    task (system AC-001.2)'
  - 'Given the database cannot be reached, including while the service starts, when the platform calls
    `GET /ready` and `GET /health`, then `/ready` answers `503` with `{"status": "not ready"}` and `/health`
    answers `200`; the process keeps running (system AC-001.2)'
  - Given the database was unreachable and becomes reachable again, when `GET /ready` is called, then
    it answers `200` within 30 seconds without a restart of the service, and `POST /tasks` and `GET /tasks`
    answer `201` and `200` again (system AC-001.2)
  - 'Given the service is running, when a client sends `POST /tasks` with `{"title": "Buy milk", "due_date":
    "2026-12-31"}` or `{"title": "Buy milk", "due_date": null}` and it answers `201`, then the next `GET
    /tasks` lists that task as its last element with the same `id`, `title` and `due_date` (system AC-001.5)'
  - Given the service is running, when a client sends `POST /tasks` with `title` missing, `""` or 201
    characters long, then the response is `422` with a `detail` entry whose `loc` is `["body", "title"]`,
    whose `type` is `missing`, `string_too_short` or `string_too_long` respectively and whose `msg` is
    a non-empty string, and no task is stored (system AC-001.6)
  arguments: |
    The database arrives as DATABASE_URL and PG* from `uses: postgres` (CloudNativePG Secret). The table is created by the
    service itself, idempotently, on the first successful connection, never as a startup step that can fail the process.
    Creation order is kept by a server-side sequence column, not by the uuid `id`. Request/response shapes and validation
    of the Task API's spec 001 stay unchanged; only its AC-001.7 is replaced. Smoke tests keep `smoke-<uuid>` titles.
  depends_on: []
  done: true
- id: taskboard29-web
  shape: web-nextjs
  summary: Start page that lists the tasks and creates a task through the Task API
  acs:
  - AC-001.3
  - AC-001.4
  - AC-001.5
  - AC-001.6
  - AC-001.7
  criteria:
  - Given `GET {TASK_API_URL}/tasks` answers `200` with tasks, when a person opens the start page `/`,
    then the page lists every returned task in the returned order (oldest first), each showing its `title`
    and, when `due_date` is not null, the date as `YYYY-MM-DD`; a task with `due_date` null shows no date
    (system AC-001.3)
  - Given `GET {TASK_API_URL}/tasks` answers `200` with `[]`, when a person opens the start page, then
    the page shows the text "No tasks yet." and the create form with a title field and a date input for
    the due date (system AC-001.4)
  - 'Given the start page is open, when a person enters the title "Buy milk", optionally picks a due date
    and submits, then the web server sends `POST {TASK_API_URL}/tasks` with `{"title": "Buy milk", "due_date":
    "YYYY-MM-DD" or null}`, and on `201` the returned task appears at the end of the list without a page
    reload and the title field is empty again (system AC-001.5)'
  - Given the start page is open, when a person submits an empty or whitespace-only title or one longer
    than 200 characters, then the page shows "Enter a title of 1 to 200 characters." next to the title
    field, keeps the entered values and sends no request to the Task API (system AC-001.6)
  - Given the Task API answers `POST /tasks` with `422` and a `detail` entry whose `loc` ends in `title`,
    when the form shows the response, then the page shows that entry `msg` next to the title field and
    keeps the entered values; an entry whose `loc` ends in `due_date` shows its `msg` next to the date
    input (system AC-001.6)
  - Given `GET {TASK_API_URL}/tasks` cannot be reached, takes longer than 5 seconds, or answers anything
    but `200` with a JSON array, when a person opens the start page, then the page shows "Tasks could
    not be loaded. Try again later." and no task list (system AC-001.7)
  - Given `POST {TASK_API_URL}/tasks` cannot be reached, takes longer than 5 seconds, or answers any status
    other than `201` and `422` (for example `503`), when a person submits a valid task, then the page
    shows "The task could not be saved. Try again." with no field message and keeps the entered values
    (system AC-001.7)
  arguments: |
    TASK_API_URL (default http://localhost:8080 for local runs) is read on the server only; the browser talks to the web
    server (a Server Action or a route handler of this repo), never to the Task API, because the API is reached by its
    in-cluster service name. Document TASK_API_URL in docs/env-vars.md. Smoke tests that create tasks are @smoke @writes
    with `smoke-<uuid>` titles; keep a read-only @smoke check that the start page loads.
  depends_on: []
  done: true
---

## taskboard29-gitops — Declare the postgres database, give it to the Task API and wire the web site to the API

**Shape:** `gitops-app` · **Criteria:** AC-001.1, AC-001.3, AC-001.5 · **Depends on:** []

The system has no database yet (`system.yaml` declares no `resources:`). The entry declares `postgres` (a CloudNativePG cluster in dev), adds `uses: [postgres]` to `taskboard29-api` so its pods get `DATABASE_URL` and `PGHOST`, `PGPORT`, `PGDATABASE`, `PGUSER`, `PGPASSWORD` from the generated Secret (the storage half of AC-001.1), and sets `TASK_API_URL: http://taskboard29-api` on `taskboard29-web` (A8: the API's ClusterIP Service listens on port 80), which AC-001.3 and AC-001.5 need to reach the API. Both components are already exposed in dev; no replicas, resources or new hosts change. It lands before the component PRs merge, so the API's first persistent build finds its database.

## taskboard29-api — Keep tasks in Postgres and report the database in readiness

**Shape:** `service-python` · **Criteria:** AC-001.1, AC-001.2, AC-001.5, AC-001.6 · **Depends on:** []

The in-memory `TaskStore` is replaced by a Postgres-backed store behind the same dependency, so tasks survive restarts and are shared by every instance (AC-001.1). The API owns the database failure behaviour: `503` on the task endpoints, `/ready` tied to the database, `/health` independent of it, recovery without a restart (AC-001.2). It is the server side of AC-001.5 (a created task is listed by `GET /tasks`) and the provider of the shared title rules behind AC-001.6. Its first criterion replaces its own AC-001.7 of spec 001 ("tasks created before a restart are not listed after it"), and the new spec drops that spec's non-goals on persistence and replica sharing. Request and response shapes, validation and the `422` format stay as spec 001 built them.

## taskboard29-web — Start page that lists the tasks and creates a task through the Task API

**Shape:** `web-nextjs` · **Criteria:** AC-001.3, AC-001.4, AC-001.5, AC-001.6, AC-001.7 · **Depends on:** []

The starter page `/` becomes the task board (A4): the list, the empty state, the create form, the title check before sending and the two failure messages (A5, A6, A7). The web server calls the Task API at `TASK_API_URL`; the database is never read from here (A1).

Neither component depends on the other's code: the contract below is fixed, so both build in parallel; the gitops entry goes first.

## Contract

All calls are unauthenticated JSON over HTTP inside the dev namespace (Non-goals: no access control). Only the web server calls the Task API, at `TASK_API_URL` (`http://taskboard29-api` in the cluster). Shapes are those of the Task API's spec 001, unchanged.

### `POST /tasks` (provider: taskboard29-api, consumer: taskboard29-web)

Request body, JSON object (other fields ignored):

| Field | Type | Rules |
|---|---|---|
| `title` | string | required, not `null`; 1 to 200 characters; not whitespace-only; stored and returned as sent, not trimmed |
| `due_date` | string or `null` | optional, default `null`; exactly `YYYY-MM-DD` and a real calendar date; past dates allowed. The web site sends the value of its date input, or `null` when it is empty |

Responses:

- `201`: the stored task `{"id": "<opaque non-empty string>", "title": "<as sent>", "due_date": "YYYY-MM-DD" | null}`; it is committed to the database before the response is sent.
- `422`: invalid input, nothing stored; body described in Errors.
- `503`: the database cannot be reached, nothing stored; body `{"detail": "The task store is unavailable."}`.

### `GET /tasks` (provider: taskboard29-api, consumer: taskboard29-web)

- `200`: JSON array of every stored task, in creation order (oldest first), each exactly `{"id", "title", "due_date"}` as its create response returned them; `[]` when none exists. No query parameters, no pagination.
- `503`: the database cannot be reached; body `{"detail": "The task store is unavailable."}`.

### Probes of taskboard29-api (caller: the platform)

- `GET /health`: `200` `{"status": "ok"}` whenever the process runs, independent of the database.
- `GET /ready`: `200` `{"status": "ready"}` when a check query (`SELECT 1`) succeeds within 2 seconds, else `503` `{"status": "not ready"}`. Each call checks again; a failure is never cached, so readiness returns at the next probe after the database is back (kubelet probes every 10 seconds, well inside the 30 seconds of AC-001.2).

### Database (provider: the gitops entry, consumer: taskboard29-api)

The CloudNativePG Secret of `postgres` gives `DATABASE_URL` (a `postgresql://` URI) and `PGHOST`, `PGPORT`, `PGDATABASE`, `PGUSER`, `PGPASSWORD`. The API creates its own table on first connection; no other component reads the database.

### Rules

The rule ids are the pydantic error `type` values the Task API already returns in `detail[].type`, so the provider meets the contract with its spec 001 validation unchanged.

```yaml
rules:
  - id: missing
    endpoint: POST /tasks
    field: title
    kind: required
    value: true
    provider: taskboard29-api
    consumers: [taskboard29-web]
  - id: string_too_short
    endpoint: POST /tasks
    field: title
    kind: min_length
    value: 1
    provider: taskboard29-api
    consumers: [taskboard29-web]
  - id: string_too_long
    endpoint: POST /tasks
    field: title
    kind: max_length
    value: 200
    provider: taskboard29-api
    consumers: [taskboard29-web]
```

Rules no tool checks: a whitespace-only `title` is rejected by both sides (the API answers `422` with `loc` `["body", "title"]` and `type` `value_error`); the web site's own check shows "Enter a title of 1 to 200 characters." for every one of these title cases and sends nothing. Length counts characters (Unicode code points), not bytes, on both sides. `due_date` must be a real `YYYY-MM-DD` date; the web site's date input produces only that form or nothing.

### Errors

```yaml
errors:
  status: 422
  body:
    list: detail
    field: loc
    rule: type
    message: msg
  unlisted:
    message: "The task could not be saved. Try again."
```

A `422` body is FastAPI's standard validation error: `{"detail": [{"type": "<rule id or other pydantic type>", "loc": ["body", "<field>"], "msg": "<text>", "input": <value>}]}`. `loc` is a path whose last element names the field; the consumer matches the field by that last element and also accepts `loc` given as a plain string. The web site shows the `msg` of an entry for `title` next to the title field and of an entry for `due_date` next to the date input, and keeps the entered values; a `422` with no entry it can place is treated as unlisted.

Any other response to `POST /tasks` (including `503`, any `5xx`, a body that is not JSON, no answer, or a timeout) is unlisted: the page shows "The task could not be saved. Try again." with no field message and keeps the entered values. For `GET /tasks`, anything other than `200` with a JSON array (including `503`, no answer or a timeout) makes the page show "Tasks could not be loaded. Try again later." and no list.

### Timeouts

- Web server to `GET /tasks`: 5 seconds in total, no retry; on timeout or connection error the page shows "Tasks could not be loaded. Try again later."
- Web server to `POST /tasks`: 5 seconds in total, no retry (a retry could create the task twice); on timeout or connection error the page shows "The task could not be saved. Try again." and keeps the values.
- Task API to Postgres: connect timeout 2 seconds, statement timeout 5 seconds; a request that cannot get a working connection answers `503` within 10 seconds and never hangs. Connections are re-established per request after a failure, so no restart is needed when the database comes back.
- `GET /ready`: its check query has 2 seconds; slower counts as not ready.

## gitops-app PR

The gitops entry (postgres resource, `uses: postgres` on `taskboard29-api`, `TASK_API_URL` on `taskboard29-web`) lands before the component PRs merge. The spec is dev only (`environments: [dev]`), so no staging or prod pin is planned: dev follows `main`, and `/system:ship` pins both builds in its dev compose PR. After Argo reconciles dev, verify: the CloudNativePG cluster of `postgres` is healthy in `taskboard29-dev`; the `taskboard29-api` pod has `DATABASE_URL` and is Ready; creating a task, restarting the API deployment and calling `GET /tasks` still lists it; `http://taskboard29-web.taskboard29-dev.localhost:8088/` lists the tasks and creates one.
