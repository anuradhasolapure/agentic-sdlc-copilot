# Story: STK-2

## Design review
PASS

Stage 3 running, Stages 1–2 approved, and no open questions: confirmed by the orchestrator. Local readback of the approved inputs (SHA-256): `requirements.md` `2dc0c93251ca2826dbc774d4384c74f27cd86fc1aaddb8c74720e96eec5099ac`; `architecture.md` `5bcd5ea1181f517bb1023e04543caea9d27d8ef936674a7d2dfa590bad82a384`. No governance call or gate action was taken.

| Check | Independent finding and implementation guardrail |
|---|---|
| Baseline and source | `docs/baseline-hld.md` §§3–5 and `backend/app.py:233–324` agree on the active-only joined list, retained return history, and separate issue/return writes. Q-001/DEC-002 and DEC-004 eliminate the existing UTC comparison (`frontend/script.js:14,242–252`): read server-local `date.today()` once and use date subtraction, not elapsed hours. DEC-006 preserves the exact SQL and write transactions. No migration or index is needed. The targeted application, tests and baseline have no diff against the cached `origin/master`. Baseline §7 predates the checked-in tests and governance-only CI; no separate application LLD was found. Framework HLD/LLD describe the human gates, not application behavior. |
| Compatibility and regression | Keep the ordered 200 JSON array and all eight legacy fields; add only `is_overdue` and `days_overdue`, with `Cache-Control: no-store` (DEC-004). No query parameter; an unrecognized `overdue` query string stays ignored (ER-03 N/A). The loan regression test uses individual keys. Member-deletion tests compare two entire GETs; fix the clock in the regression run, not the existing assertions. Issue/return status, bodies, stock updates and history are unchanged. |
| Integrity and disclosure | DEC-003: one malformed active row fails the whole GET; log only its numeric loan ID and return the fixed 500 JSON without rows or trace details. On Python 3.12, `fromisoformat` accepts forms such as `20250309` and ISO week dates, which violate the stored `YYYY-MM-DD` contract and lexical ordering. Require a successful parse **and** a canonical `parsed.isoformat()` round-trip match. Limit handling to date validation; don't catch SQL failures. The existing development debugger, permissive CORS and lack of auth are baseline limitations, not changes or production assurances. |
| UI and state | DEC-005: filter only the loan cards and displayed count, not shared `loans` or Return options. Use the native labelled checkbox next to the existing Active loans heading. Render dynamic card text with `textContent`, and use server booleans and integer counts; no new HTML interpolation of API values. Keep existing stamp classes and selectors. The existing `refreshAll()` failure toast stays unchanged for both network and handled 500 responses per the approved design; it does not expose raw errors or render a partial response. If a refresh fails after an earlier success, the previous snapshot remains visible (not proof of freshness). Successful refreshes after mutations and reloads update the list; toggling does not fetch. |

No blocking design findings. This is a design verdict, not an implementation, test, or release verdict.

## Tasks and allowed paths

Stage 4 starts only after Stage 3 approval and separately authorized branch setup by the orchestrator/human. Current branch: `chore/workflow-persistence-v2`; local default ref: `origin/master`. Recheck the approved inputs, source baseline and unrelated work at handoff. The Stage 4 allowlist is **only** the five exact paths below, including its required summary. Changes outside those paths require reapproval; no CSS, manifest, CI, existing tests, upstream artifacts, database, config, or governance edits.

| Task | REQ / AC | Exact Stage 4 path and scope | Depends on |
|---|---|---|---|
| TASK-01 | REQ-01/AC-01, REQ-03/AC-03, REQ-04/AC-04, REQ-05/AC-05 | `backend/app.py` — `list_loans` only. Keep the exact static SELECT, joins, active predicate and due-date ordering. Snapshot today once, validate each due date, add boolean and non-negative integer metadata, then serialize the full array. Apply `Cache-Control: no-store` on success and the handled malformed-date failure. No data writes or changes to issue/return, DB error handling or CORS. | Stage 4 entry |
| TASK-02 | REQ-02/AC-02, REQ-04/AC-04 | `frontend/index.html` — add unchecked `#loan-filter-overdue` with visible associated label “Show overdue only” by “Active loans”; preserve current IDs and forms. Use native keyboard/focus behavior. | Stage 4 entry |
| TASK-03 | REQ-01/AC-01 through REQ-05/AC-05 | `frontend/script.js` — edit `renderLoanList`, add in-memory checkbox state and change handler, remove unused `todayISO`. Preserve the card layout/stamp styling and current unfiltered count/empty text. Use `is_overdue === true`, render the day count as text after base-10 integer coercion, and keep filtered count/empty text distinct. Do not change `renderDeskSelects`, `refreshAll`, or issue/return handlers. | TASK-01 response contract; TASK-02 selector |
| TASK-04 | REQ-06/AC-06; API coverage for REQ-01/03/04/05 and ER-01/04 | `tests/app/test_loan_overdue.py` (new) — deterministic `unittest`/Flask API tests, including read-only state and error contract. Run targeted and existing application regressions. | TASK-01 |
| TASK-05 | REQ-06/AC-06; trace REQ-01/AC-01 through REQ-05/AC-05 | `docs/stories/STK-2/implementation-summary.md` (new) — template, scope/diff, mapped changes, commands, exit codes and limitations; identify Stage 6 UI verification, not yet run. | TASK-01–04 |

**Stage 6 only:** TASK-06 (REQ-02/03/04/05/06 ↔ AC-02/03/04/05/06; ER-02/04) adds `tests/ui/test_loan_overdue.py` and records independent verification in `docs/stories/STK-2/verification-report.md`. Depends on TASK-01–05, Stage 5 approval, and usable Playwright tooling. Neither file is a Stage 4 application/test change. QA reruns the Stage 4 API and regression suites as well as UI verification.

## Test strategy

**API isolation:** Fresh `TemporaryDirectory` and absolute SQLite `test.sqlite3` per case. Import `backend.app` without running its `__main__`; patch `DB_FILE` **before** `init_db` and patch `backend.app.date` with a real `date` subclass overriding `today` (inherits `fromisoformat`). Use Flask's test client and synthetic books/members/loans, bind fixture parameters, enable foreign keys on separate fixture connections, and close all connections before Windows cleanup. Never open either repository `library.db`. Compare response status, JSON value/type and persisted loan/stock snapshots as appropriate. Default fixture today `2025-03-10`; explicit overrides below.

**UI isolation:** Python Playwright sync API under `unittest`; serve only the `frontend` directory on loopback with an in-process static server on an ephemeral port. Intercept the exact `http://localhost:5000/api` requests, including preflights if sent, and return synthetic fixture JSON with CORS headers; fail unexpected API traffic and block remote assets (including Google Fonts). No live Flask server, customer records or database in the browser suite. New browser context per case. Use labels/roles and scoped locators (`#loan-list`, `#loan-count`, `#return-loan`, `#return-result`, `#toast`), web-first assertions, and request observation, not sleeps. Close context, browser and static server in cleanup.

| Test ID | Trace | Fixture and expected evidence |
|---|---|---|
| TEST-01 (API) | AC-01/03/04/06; S01.1–4, S03.1–3, S04.4, S06.1/2 | Insert active rows out of due-date order for fixture−400, −5, −1, 0, +1. GET 200, exact sorted IDs, all eight legacy values intact plus strict boolean/integer metadata; day counts `400, 5, 1, 0, 0`, overdue IDs exactly first three. Check `Cache-Control: no-store`, unchanged CORS, and no change in loan/stock snapshots. Repeat with `?overdue=invalid`: same 200 array. |
| TEST-02 (API) | AC-01/06; S01.5, S06.1 | Use synthetic instant `2025-03-09T19:00:00Z` (= `2025-03-10 00:30` at UTC+05:30). Patched server date is March 10, not UTC March 9. Due March 9 → true/1; due March 10 → false/0. Assert a single `today()` call for a multirow request. With a second request and patched March 11, the same due March 10 row becomes true/1; dates and stock unchanged. No host timezone or real-clock changes. |
| TEST-03 (API) | AC-03/06; S03.4, S06.2 | Parameterize due→today: `2025-02-28`→`2025-03-10` = 10; `2024-12-31`→`2025-01-01` = 1; `2024-02-28`→`2024-03-01` = 2. Assert 200, true, exact count and unchanged dates. |
| TEST-04 (API) | AC-05/06; S05.1–3, S06.3 | Seed a late-returned past-due row and an overdue active row. GET 200 lists only the active row. Return it: 200 with fixture return date; verify persisted return date, one restored copy, and history retained. GET 200 empty array with no-store. |
| TEST-05 (API) | AC-06, ER-04 / DEC-003 | Mix a valid row with one corrupt active row per subcase: invalid text, impossible calendar date, compact ISO, week ISO, and non-text BLOB. Assert exact 500 `{"error":"active loans could not be loaded"}`, no-store, no partial rows, one ERROR containing only the loan ID as row data (no raw date/name/title or traceback), and unchanged persisted rows/stock. NULL is rejected by the unchanged schema; if exercising the parse path with a mocked row, expect the same generic 500. A corrupt date on a returned row must not poison a valid active list. |
| TEST-06 (UI) | AC-01/02/03/06; S01.5, S02.1–2, S03.1–3 | Stub due March 5 (overdue 5), March 9 (overdue 1) and March 10 (not overdue) in ascending server order. Set browser time to the TEST-02 instant before loading; March 9 must still show `OVERDUE` and `1 day overdue`, March 5 `5 days overdue`, March 10 `OUT` and no count. Assert scoped card order, exact stamp text, and that markup-shaped synthetic title/member text renders literally, not as an element. |
| TEST-07 (UI) | AC-04/06; S04.1–5, S06.4 | Mixed fixture: checkbox starts unchecked, activate via keyboard, and verify list IDs/titles, order and count switch from all active to exactly the overdue subset. Clearing restores all; Return options are unchanged and toggles make no new GET. Reload resets filter. With only non-overdue loans, checked view has `0 overdue loans` and “No overdue loans right now.” With no active loans, unchecked view has “Nothing checked out right now.” |
| TEST-08 (UI) | AC-04/05/06; S04.5, S05.1 | Mock a successful POST return and next full GET without that ID. With filter on, return an overdue loan; assert selected endpoint called, `RETURNED` feedback, filter still checked, updated count, and no loan in either list mode or Return options. Also return a non-overdue loan from the same dropdown while filtered and verify it disappears from the unfiltered list. |
| TEST-09 (UI) | AC-06, ER-02/04 | Separate cases: abort the loan request; fulfill it with DEC-003's 500 JSON. The existing fixed toast appears in both cases; assert no exposed server error or partial cards/options. After a successful initial load, force a refresh with 500 and assert the last complete list remains unchanged. |
| TEST-10 (baseline API) | AC-04/05/06; S06.5, ER-01 | Run existing `test_loan_regression.py` and `test_member_deletion.py` unchanged. Check issue 201 and +14 days, return 200, repeat 409, missing 404, stock/persistence, active-only listing and refused member deletion equality. Clock-controlled regression command below avoids the cross-midnight comparison risk. |

**Planned Windows commands** (PowerShell from repo root, run separately and record each `$LASTEXITCODE` immediately, with test counts):

```powershell
& .\.venv\Scripts\python.exe -B -m unittest discover -s tests/app -p 'test_loan_overdue.py' -v
@'
import datetime
import sys
import unittest
from unittest.mock import patch
from backend import app as appmod

class FixedDate(datetime.date):
    @classmethod
    def today(cls):
        return cls(2025, 3, 10)

with patch.object(appmod, 'date', FixedDate):
    suite = unittest.defaultTestLoader.discover('tests/app')
    result = unittest.TextTestRunner(verbosity=2).run(suite)
sys.exit(not result.wasSuccessful())
'@ | & .\.venv\Scripts\python.exe -B -
& .\.venv\Scripts\python.exe -B -m pip show playwright
& .\.venv\Scripts\python.exe -B -m unittest discover -s tests/ui -p 'test_loan_overdue.py' -v
git --no-pager diff --check
git --no-pager status --short
```

First two commands: Stage 4 and Stage 6. Playwright probe and UI suite: Stage 6. Prefer installed Edge via Chromium `channel="msedge"` after confirming a launch works; cache directories alone do not prove driver compatibility. Python Playwright is absent from the project venv; obtain separate human authorization to provision it in the venv before browser execution (no repo dependency/config change). Missing package or nonfunctional browser blocks QA, not this design verdict. No runtime command, test, package installation or browser launch was performed at Stage 3.

## Dependencies and risks

- **Release pairing:** ship backend metadata and its UI consumer together. If sequencing is unavoidable, release backend first (additive); roll back UI first, then backend, to avoid a new UI treating legacy payloads as non-overdue. Freshness is per successful fetch, not an automatic midnight refresh. No cache, schema, stored-value repair or database rollback is part of the story.
- **Bad persisted data:** explicit all-or-nothing failure is intentional. A support operator can identify the row from the logged loan ID; data correction would be separately authorized. Full-page refresh failure retains the previous view and does not imply the loan write failed. No broad exception handling, printing rows, production debugger changes, or data edits.
- **Rollback:** before commit, revert only this story's approved source/test changes to the pre-implementation snapshot; preserve unrelated/untracked work and report the rollback for the orchestrator. After commit, propose an authorized revert of the paired story changes (no reset, force push, merge or approval by the specialist). Re-run the unchanged application regression suites on the reverted code; do not restore or open any production DB. Story documents and governance reports are not rollback targets for the specialist.
- **Actual Stage 3 evidence:** `git --no-pager status --short --branch` and `git --no-pager symbolic-ref --short refs/remotes/origin/HEAD` → 0 each (only pre-existing untracked `docs/stories/STK-2/`; expected branch/default). `Get-FileHash` of the two upstream files succeeded. `git --no-pager diff --name-status origin/master HEAD -- backend frontend tests/app config/project.json docs/baseline-hld.md` → 0, no differences; `git --no-pager ls-tree -r --name-only origin/master -- backend frontend tests/app docs/baseline-hld.md`, `git --no-pager ls-files tests .github/workflows`, and pre-edit `git --no-pager diff --check` → 0. Read-only source, template, scoped rules, `config/project.json`, and `.venv/pyvenv.cfg` inspected. PowerShell tooling checks completed with exit 0: configured `.venv/Scripts/python.exe` exists, venv reports Python 3.12.10 and Flask 3.1.3 metadata, Playwright module absent, Edge executable present at the standard path. One combined inspection was denied by the terminal hook before execution; no command exit code. Allowed file reads supplied the source evidence.
