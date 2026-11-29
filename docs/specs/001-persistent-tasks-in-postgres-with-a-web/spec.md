---
spec_id: 001-persistent-tasks-in-postgres-with-a-web
title: Persistent tasks in Postgres with a web UI to view and create them
status: done
priority: P1
shape: gitops-app
environments: [dev]
---

# 001 — Persistent tasks in Postgres with a web UI to view and create them

## Problem

The Task API keeps tasks only in the memory of its running process: every restart or redeploy loses all of them, and two instances would each hold a different list. The web site is still the starter page, so a person can reach tasks only by calling the API by hand. Now that the API's request and response shapes exist, tasks should be kept in the system's Postgres database, and people should see and create tasks in the browser.

## Stories

As a user of the taskboard, I want the tasks I create to still be there after the system restarts or is redeployed, so that I can rely on the board as a record of my work.
**Repos:** taskboard29-api, taskboard29-gitops

As a user of the taskboard, I want to open the web site and see every task with its title and due date, so that I know what work is recorded.
**Repos:** taskboard29-web, taskboard29-api, taskboard29-gitops

As a user of the taskboard, I want to create a task with a title and an optional due date in the web site, so that I do not need to call the API by hand.
**Repos:** taskboard29-web, taskboard29-api

## Acceptance criteria

- **AC-001.1** Given tasks A and then B were created with `POST /tasks`, when every instance of the Task API is restarted or redeployed and a client then sends `GET /tasks`, then the response is `200` with a JSON array that contains A before B, each with the same `id`, `title` and `due_date` the create response returned.
- **AC-001.2** Given the Task API cannot reach its database, when a client sends `POST /tasks` with a valid body or `GET /tasks`, then the response is `503` with a JSON error body and no task is created, and `GET /ready` answers `503` while `GET /health` still answers `200`; once the database is reachable again, `GET /ready` answers `200` within 30 seconds without a restart.
- **AC-001.3** Given tasks exist, when a person opens the web site's start page, then the page lists every task the Task API returns from `GET /tasks`, oldest first, each showing its title and, when it has one, its due date as `YYYY-MM-DD`; a task without a due date shows no date.
- **AC-001.4** Given no task exists, when a person opens the web site's start page, then the page shows the text "No tasks yet." and the form to create a task.
- **AC-001.5** Given the start page is open, when a person enters the title "Buy milk", optionally picks a due date, and submits the form, then the new task appears at the end of the list without the person reloading the page, the form's title field is empty again, and `GET /tasks` on the Task API lists the task with the same title and due date.
- **AC-001.6** Given the start page is open, when a person submits the form with an empty or whitespace-only title, or a title longer than 200 characters, then the page shows the message "Enter a title of 1 to 200 characters." next to the title field, keeps the entered values, and no task is created.
- **AC-001.7** Given the Task API is unreachable or answers with an error, when a person opens the start page, then the page shows "Tasks could not be loaded. Try again later." instead of the list; when a person submits a valid task in that state, the page shows "The task could not be saved. Try again." and keeps the entered values.

## Non-goals

- Editing, completing or deleting tasks, in the API or the web site; fetching a single task.
- Filtering, sorting options and pagination of the list.
- Users, ownership, sign-in and access control: the API and the web site stay open to anyone who can reach them, as decided for the Task API's spec 001 and confirmed for this spec on 2026-11-29 (dev only); access control comes in a follow-up spec before any environment beyond dev holds real data.
- Carrying over tasks held in memory at the moment of the switch: they are lost on the first deploy, as they are on any restart today.
- Database backups and restore; promoting the system to staging or prod.
- Changing the API's request and response shapes or its validation rules (the Task API's AC-001.1 to AC-001.6 stay as they are).

## Assumptions

- **A1** The system gets one Postgres database used by the Task API only; the web site never reads the database directly and goes through the Task API (other option: the web site reads the database too; affects AC-001.3, AC-001.5).
- **A2** Tasks keep the existing shape (`id`, `title`, `due_date`) and the list order stays creation order, oldest first, now also across restarts (other option: newest first; affects AC-001.1, AC-001.3).
- **A3** With the database unreachable the API answers `503` with a JSON error body and reports not ready, but stays live, so the platform does not restart it in a loop (other option: fail liveness too; affects AC-001.2).
- **A4** The task list and the create form live on the web site's start page `/`, one page (other option: a separate `/tasks` page; affects AC-001.3 to AC-001.7).
- **A5** The web site checks the title with the API's rules (1 to 200 characters, not whitespace-only) before sending and also shows the API's `422` for the same field; the due date is chosen with a date input, so no free-text date can be entered (other option: rely on the API's `422` only; affects AC-001.6).
- **A6** The user-facing texts are English and exactly: "No tasks yet.", "Enter a title of 1 to 200 characters.", "Tasks could not be loaded. Try again later.", "The task could not be saved. Try again." (other option: other wording; affects AC-001.4, AC-001.6, AC-001.7).
- **A7** A task without a due date shows no date in the list, rather than a placeholder (other option: "No due date"; affects AC-001.3).
- **A8** The web site reaches the Task API inside the environment by its service name, wired in the system's configuration (other option: through the API's public host; affects AC-001.3, AC-001.5).

## Notes for the architect

- This spec changes the Task API's AC-001.7 ("tasks created before a restart are not listed after it") and the non-goals "Persistence beyond the life of the process" and "Sharing tasks across several replicas" of the Task API's spec 001; the API's component spec derived from this plan should supersede that criterion with `(replaces AC-001.7)`.
- The database is declared with `/resource:add postgres` and given to the API with `uses: [postgres]`; no database resource exists yet.

## Open questions

- ~~Tasks now persist and the web site makes them visible and writable to anyone who can reach it, with no sign-in. Is that acceptable for this spec, given the components run only in dev? (suggested: yes, keep the earlier decision: no access control now, a follow-up spec before any environment beyond dev holds real data; affects new criterion)~~ Answered 2026-11-29: yes, dev only; no sign-in, access control in a follow-up spec before any environment beyond dev holds real data. Folded into Non-goals and `environments: [dev]`.

<!-- Priority levels (spec 196) for the product-manager's PRIORITY line: P0 an outage, data loss, a security problem, or something that blocks all other work; P1 a normal bug or feature; the fallback when nothing signals urgency; P2 cosmetic, a convenience, or something with an easy workaround. A reason is "P<n>: <phrase>", one of: P0: outage, data loss, security problem, blocks all other work; P1: normal bug or feature; P2: cosmetic, convenience, easy workaround. -->

## Changelog

- 2026-11-29 created
- 2026-11-29 priority P1 proposed: P1: normal bug or feature
- 2026-11-29 amended: open question on access answered (yes, dev only: no sign-in, access control in a follow-up spec), recorded as a non-goal and `environments: [dev]`
- 2026-11-29 approved
- 2026-11-29 building
- 2026-11-29 done
