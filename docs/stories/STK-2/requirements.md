# Story: STK-2

## Objective
**Sources (read-only verified):** Jira [STK-2](https://anuradha-solapure.atlassian.net/browse/STK-2) (To Do); parent [STK-6](https://anuradha-solapure.atlassian.net/browse/STK-6) (circulation enhancement epic, To Do). Baseline: `docs/baseline-hld.md` (approved, DEC-001). Persisted resolutions: Q-001, Q-002, DEC-002 (applied below).

As a librarian, I want to identify overdue book loans so I can follow up with members.

**Jira acceptance criteria (AC-01..AC-06):** AC-01 identify active loans whose due date has passed; AC-02 overdue indicator; AC-03 count days overdue; AC-04 overdue-only view filter; AC-05 returned loans are never overdue; AC-06 automated boundary tests.

**Current behaviour (inspection of `backend/app.py`, `frontend/script.js`, `frontend/index.html`):**
- `GET /api/loans` returns only loans with `return_date IS NULL`, joined with `book_title` and `member_name`, `ORDER BY loans.due_date`. Fields: `id, book_id, member_id, issue_date, due_date, return_date, book_title, member_name`. No filter parameter and no overdue field.
- `POST /api/loans` computes `due_date` = `date.today()` + `LOAN_DAYS` (14) using the **server-local calendar date**. Return sets `return_date = date.today().isoformat()` (404 if loan missing, 409 if already returned).
- The UI (`renderLoanList`) marks a loan overdue when `due_date < todayISO()` and shows an `OVERDUE` or `OUT` stamp. `todayISO()` is `new Date().toISOString().slice(0,10)`, the **UTC** date.
- The UI shows no overdue-day count and no overdue-only filter. Count text reads "N active loan(s)".

**Date rule: current versus target**

| | Current | Target (Q-001) |
|---|---|---|
| Loan issue / return date | Server-local date (`date.today()`) | Unchanged |
| Overdue classification and day count | Browser UTC date (UI only); no server classification | Server-local calendar date ("today"), matching loan issuance |

Near local midnight or in zones such as UTC+05:30, UTC and server-local dates differ, so the current UI can misclassify a loan by one day. The target removes that divergence.

## Scope
**In scope**
- Defining "overdue" for active loans, including the due-date boundary, using the server-local calendar date.
- Overdue indicator and days-overdue count per overdue loan.
- Overdue-only view on request, with return to the full active list.
- Returned loans never overdue.
- Automated due-date boundary tests (AC-06), delivered in a later stage.

**Out of scope**
- Other STK-6 features (deletion, renewal, statistics, reservations), loan history, authentication, schema migration, notifications, fines.
- Changes to issue/return semantics or the 14-day loan period.
- API design and placement of computation or filtering (server, client or both): deferred to Stage 2 (DEC-002). No requirement to change the API; any addition must be backward compatible.

## Requirements and acceptance criteria
Platform-neutral behaviour only. "Today" means the server-local calendar date.

| REQ | AC | Requirement | Verifiable scenarios |
|---|---|---|---|
| REQ-01 | AC-01 | An **active** loan (`return_date` null) is overdue if and only if `due_date` is strictly earlier than today. A loan due today is not overdue. The rule is identical everywhere overdue status is shown or filtered. | S01.1 due yesterday: overdue. S01.2 due today: not overdue. S01.3 due tomorrow: not overdue. S01.4 due 400 days ago: overdue. S01.5 near local midnight where UTC date differs from server-local date: classified by server-local date. |
| REQ-02 | AC-02 | Each overdue loan shows an overdue indicator in the loan list; a non-overdue active loan shows none. The existing `OVERDUE`/`OUT` stamp behaviour is retained. | S02.1 overdue card shows `OVERDUE`. S02.2 non-overdue card shows `OUT`, not `OVERDUE`. |
| REQ-03 | AC-03 | Each overdue loan shows days overdue = whole calendar days from `due_date` to today (positive integer). Non-overdue loans show no count. Singular/plural wording is a UI detail. | S03.1 due yesterday: 1. S03.2 due 5 days ago: 5. S03.3 due today: no count. S03.4 counts correct across month, year and leap-day boundaries. |
| REQ-04 | AC-04 | A librarian can restrict the view to overdue loans and return to the full active list. The overdue-only view contains exactly the loans meeting REQ-01. With none overdue, an empty-state message distinct from "Nothing checked out right now" is shown. Default listing and sort (active only, ordered by `due_date` ascending) and return controls are preserved when no filter is chosen. Count text reflects what is displayed or states the filter. | S04.1 mixed loans: filter shows only overdue ones. S04.2 clearing filter shows all active loans. S04.3 none overdue: empty-state message. S04.4 no filter: output matches current behaviour plus indicator and days; sort unchanged. S04.5 Return dropdown and return action still list and return all active loans. |
| REQ-05 | AC-05 | A returned loan (`return_date` set) is never reported or displayed as overdue, even if returned after `due_date`. Returning an overdue loan removes it from the overdue view and the list. | S05.1 overdue loan returned: no longer shown or overdue. S05.2 loan returned late: not overdue. S05.3 returned loan with past due date excluded from any overdue result. |
| REQ-06 | AC-06 | Automated tests cover the due-date boundary and the rules above, isolated and deterministic: temporary database (never `library.db`), controlled "today" (no real-clock dependence), assertions on status, body and persisted state. Written and run in a later stage. | S06.1 due = today-1 overdue, today and today+1 not. S06.2 day counts for 1, N, month/year/leap boundaries. S06.3 returned loans never overdue. S06.4 overdue-only result matches REQ-04. S06.5 regression: issue (201, 14-day due), return (200; repeat 409; missing 404), default listing active-only. |

**Error paths and edge cases**
- ER-01: Unknown loan ID on return: unchanged 404 `{"error":"loan not found"}`; repeat return unchanged 409.
- ER-02: Backend unreachable: UI keeps the existing toast "Can't reach the backend — is it running on port 5000?".
- ER-03: If the chosen design exposes an overdue filter parameter, an invalid value must yield a deliberate 4xx with an `error` message, not a 500 or silent ignoring.
- ER-04: Malformed or missing `due_date` is not expected (`NOT NULL`, ISO `YYYY-MM-DD`); behaviour is unspecified.

**Non-functional requirements**
- NFR-01 (compatibility): existing endpoints, response fields, status codes and issue/return semantics unchanged; default active-only listing preserved; any API addition is backward compatible so existing consumers keep working.
- NFR-02 (security): SQL values parameterised; UI text HTML-escaped.
- NFR-03 (testing): per `.github/instructions/testing.instructions.md`.
- NFR-04 (consistency): one overdue rule and day count wherever shown, no divergent client/server definitions.

**Traceability:** AC-01→REQ-01; AC-02→REQ-02; AC-03→REQ-03; AC-04→REQ-04; AC-05→REQ-05; AC-06→REQ-06.

## Constraints and open questions
**Constraints**
- Flask + stdlib `sqlite3`; static vanilla JS UI; dates stored as ISO `YYYY-MM-DD` text.
- Existing tests (`git ls-files tests`): `tests/app/test_loan_regression.py`, `tests/app/test_member_deletion.py`, `tests/governance/test_checkpoint.py`, `tests/governance/test_governance.py`, `tests/governance/test_workflow_persistence.py`. This supersedes the baseline HLD §7 statement that no tests exist; new tests must not break them.
- Jira text does not define the boundary day or day count; REQ-01/REQ-03 record the conventional interpretation.
- This stage changed only this artifact. No application, test, database, Jira or governance writes. No application tests were executed (documentation stage).

**Resolved decisions**
- Q-001: overdue classification and day counts use the server-local calendar date, matching loan issuance.
- Q-002 / DEC-002: backward-compatible loans API additions are allowed; API design and computation/filter placement deferred to Stage 2; existing consumers and default active-only listing preserved.
- Assumption A-01: the 14-day loan period and active-only default listing are unchanged.
- Defaults (non-blocking, may be refined in Stage 2): filter not persisted across reloads; sort stays `due_date` ascending; count text "N overdue loan(s)" when filtered; Return dropdown unchanged.

**Open blockers:** none.

**Read-only verification evidence (exit codes actual)**
- `git status --short` → exit 0 (only `docs/stories/STK-2/` untracked).
- `git ls-files tests` → exit 0 (five files listed above).
- `Select-String -Path backend\app.py -Pattern 'date\.today|timedelta|ORDER BY|return_date IS NULL'` → exit 0 (lines 253-254, 276-277, 310).
- `Select-String -Path frontend\script.js -Pattern 'todayISO|OVERDUE|active loan'` → exit 0 (lines 14, 242, 247-252).
- `Select-String -Path docs\baseline-hld.md -Pattern 'DEC-001|test'` → exit 0 (§7).
- Jira STK-2 and STK-6 content as supplied by the orchestrator; not re-fetched.
