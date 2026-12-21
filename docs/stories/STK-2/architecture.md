# Story: STK-2

Inputs: approved `docs/stories/STK-2/requirements.md` (SHA-256 `2dc0c93251ca2826dbc774d4384c74f27cd86fc1aaddb8c74720e96eec5099ac`), approved baseline `docs/baseline-hld.md` (DEC-001), and resolutions Q-001/Q-002/DEC-002. Code inspected read-only: `backend/app.py`, `frontend/script.js`, `frontend/index.html`, `tests/app/test_loan_regression.py`, `.github/instructions/{backend,frontend,database,testing}.instructions.md`.

## Solution
**Approach (simplest compatible design):** the server is the single source of truth for overdue status. `GET /api/loans` keeps its query, filter, ordering and existing fields. It adds two computed fields to each row: `is_overdue` (boolean) and `days_overdue` (integer). The UI stops computing overdue from the browser UTC date (`todayISO()`). It renders the indicator and day count from these fields and applies an **in-memory** overdue-only filter to the already fetched list. The Return dropdown keeps using the unfiltered list.

**Overdue rule (REQ-01, REQ-03, NFR-04), implemented once in `backend/app.py`:**
- `today = date.today()` is evaluated **once per request**. It is the server-local calendar date (Q-001), from the same `date` symbol that `issue_loan`/`return_loan` use. Existing tests already patch `backend.app.date`, so the value can be controlled in tests (REQ-06).
- For each active row: `due = date.fromisoformat(row["due_date"])`, `delta = (today - due).days`.
- `is_overdue = delta > 0` (strictly earlier than today; a loan due today is not overdue).
- `days_overdue = delta if is_overdue else 0`, which counts whole calendar days. Python `date` arithmetic handles month, year and leap-day boundaries correctly.
- Returned loans never get these fields as `true`/`>0`. The endpoint still returns only `return_date IS NULL` rows (REQ-05), and nothing is computed for returned rows.
- Data-integrity failure (ER-04 leaves behaviour unspecified; ARC-04 makes it explicit and narrow): all rows are classified before any response is built. If any active row's persisted `due_date` cannot be parsed as ISO `YYYY-MM-DD` (`ValueError`/`TypeError` from `date.fromisoformat`), the request fails as a whole:
  - The server logs one error entry with the loan id only (for example `app.logger.error("invalid persisted due_date for loan id %s", loan_id)`). It does not log the raw `due_date` value, other row data or the exception text.
  - The response is `500` with the generic structured body `{"error": "active loans could not be loaded"}`. No loan rows are returned (no partial success), and no row is silently reported as not overdue.
  - The handler catches only these two parse exceptions around the date parse. It does not catch, wrap or change the handling of `sqlite3` errors or any other exception in `list_loans`, and no other route's error handling changes.
  - Under the schema (`due_date TEXT NOT NULL`, written only by `issue_loan` via `date.isoformat()`), this path is unreachable for data created through the API. It exists so that bad persisted data surfaces as a visible failure instead of being hidden from the overdue view.

**UI behaviour (REQ-02, REQ-03, REQ-04):**
- Add a keyboard-accessible checkbox `#loan-filter-overdue` with a visible label "Show overdue only" in the "Active loans" section header of `index.html`. The state lives in a module variable in memory. It is not persisted across reloads, and it is unchecked by default.
- `renderLoanList()` derives `shown = overdueOnly ? loans.filter(l => l.is_overdue === true) : loans`. Sort order is the server order (`due_date` ascending). The `change` event re-renders only and does not fetch again.
- Stamp: `OVERDUE` when `l.is_overdue === true`, otherwise `OUT` (existing CSS classes unchanged).
- Day count: only when overdue, shown as `"1 day overdue"` / `"N days overdue"`. The value is coerced with `Number.parseInt(..., 10)` before rendering. Non-overdue cards show no count.
- Count text: unfiltered `"N active loan(s)"` (unchanged); filtered `"N overdue loan(s)"`.
- Empty states: unfiltered with no loans gives the unchanged "Nothing checked out right now." Filtered with no overdue loans gives the distinct "No overdue loans right now."
- `renderDeskSelects()` is unchanged. The Return dropdown always lists all active `loans`, independent of the filter (S04.5). After a return, `refreshAll()` fetches again and re-renders with the filter state kept, so the returned loan disappears from both views (S05.1).
- `todayISO()` is no longer used for classification. It may be removed, since it has no other caller.
- ER-02 is unchanged: `refreshAll()` keeps the existing network-error toast.
- The ARC-04 `500` needs no new UI code. `api()` throws on `!res.ok`, and the existing `refreshAll()` catch shows its fixed load-failure toast ("Can't reach the backend — is it running on port 5000?"). The server `error` text and any raw error are not shown to the user. Because `[books, members, loans]` is assigned only after `Promise.all` resolves, no partial list is rendered from the failed response.

**Traceability (REQ/AC → contract → component → verification)**

All verification below uses an isolated temporary DB and a controlled fixture date set by patching `backend.app.date` (for example `FIXED_TODAY = date(2025, 3, 10)`). "today" in the table means that fixture date, never the real clock. Exact test file names and placement are decided at Stage 3. Per REQ-06, the tests are written and run in a later stage. API and UI verification are both required.

| REQ / AC | Contract / design element | Component(s) | Verification |
|---|---|---|---|
| REQ-01 / AC-01 | `is_overdue = (today - due).days > 0`, `today` = server-local `date.today()` once per request | `backend/app.py` `list_loans` | API tests: due fixture-1 → true; fixture → false; fixture+1 → false; fixture-400 → true. S01.5: the fixture date is chosen so that it differs from the UTC date of the same instant, and the expected result is derived from the fixture only, never from the real clock. |
| REQ-02 / AC-02 | Stamp from `is_overdue` | `frontend/script.js` `renderLoanList` | UI test with a stubbed `/api/loans`: an overdue card shows `OVERDUE`; a non-overdue card shows `OUT`. |
| REQ-03 / AC-03 | `days_overdue` integer, 0 when not overdue; UI shows the count only when overdue | `backend/app.py`, `frontend/script.js` | API tests: 1; 5; due today → 0; 2025-02-28→2025-03-10 = 10; 2024-12-31→2025-01-01 = 1; 2024-02-28→2024-03-01 = 2 (leap). UI: singular/plural text, no count on non-overdue cards. |
| REQ-04 / AC-04 | Client-side filter over the unfiltered list; default output and sort unchanged | `frontend/index.html` (checkbox), `frontend/script.js` | API: `{id where is_overdue}` equals the expected overdue set, order is `due_date` ascending, and only active rows are present. UI: filter on/off, distinct empty state, count text, Return dropdown lists all active loans while filtered. |
| REQ-05 / AC-05 | Unchanged `WHERE loans.return_date IS NULL`; return semantics unchanged | `backend/app.py` | API: a late-returned loan is absent from the list, and no returned row is ever reported overdue. UI: after a return, the loan disappears from the filtered view. |
| REQ-06 / AC-06 | Controlled `today` via `mock.patch.object(backend.app, "date", ...)`, `DB_FILE` patched to a temporary file | New API and UI tests (file placement decided at Stage 3); existing `tests/app/test_loan_regression.py` and `tests/app/test_member_deletion.py` | S06.1–S06.4 as above. S06.5 regression: the existing suites pass unchanged (issue 201 with +14 days, return 200, repeat 409, missing 404, active-only listing, member-deletion listing equality). |
| ER-04 (design choice ARC-04) | Invalid persisted `due_date` → `500 {"error": "active loans could not be loaded"}`, no rows, log entry with loan id only | `backend/app.py` `list_loans`; existing `refreshAll()` catch | API test: insert an active row with an invalid `due_date` directly into the temp DB; assert status 500, the exact body, no row data in the body, and a captured log record that contains the loan id but not the raw value. UI test: a stubbed `/api/loans` 500 shows the existing load-failure toast and not the server `error` text. |

## Impacted components
| Path | Change | Notes |
|---|---|---|
| `backend/app.py` | Modify `list_loans` only. Compute two fields per row in Python after the existing `SELECT`, add the ARC-04 parse-failure response, and add the `Cache-Control: no-store` response header. | SQL text, joins, `WHERE` and `ORDER BY` unchanged. No other route and no existing DB error handling touched. |
| `frontend/script.js` | Modify `renderLoanList`. Add filter state and a `change` listener. `renderDeskSelects` and `refreshAll` keep their behaviour. | Remove the classification dependency on `todayISO()`. |
| `frontend/index.html` | Add one labelled checkbox `#loan-filter-overdue` near `#loan-count` / "Active loans". | Existing IDs (`loan-count`, `loan-list`, `return-loan`, `form-return`, `return-result`) preserved. |
| `frontend/style.css` (optional) | At most a small class for the day-count text. Reusing existing classes is preferred. | Not required. |
| New API tests (file placement decided at Stage 3) | Deterministic API tests following the existing fixture pattern (temp `DB_FILE`, patched `backend.app.date`). | Never touch `library.db` or the real clock. |
| New UI tests (file placement decided at Stage 3; required for REQ-02/03/04/05 and the ARC-04 UI path) | Playwright against a stubbed `/api/loans` or an isolated app on a temp DB with a controlled date. | Stable locators: `#loan-filter-overdue`, `#loan-list`, `#loan-count`, `#return-loan`. |

**Not impacted:** schema/`init_db`, `issue_loan`, `return_loan`, books/members routes and their error handling, CORS, `LOAN_DAYS`, `library.db`, config and governance. Existing tests need no edits (see the caller inventory).

**Callers of `GET /api/loans` (inventory from `grep '/api/loans'` over `frontend/` and `tests/`):**

| Caller | How it uses the response | Compatibility with the additive fields |
|---|---|---|
| `frontend/script.js` `refreshAll()` → `renderLoanList()` / `renderDeskSelects()` | Renders cards and the Return dropdown | Updated in the same change to use `is_overdue`/`days_overdue`. |
| `tests/app/test_loan_regression.py::test_05_active_listing_excludes_returned_loans` (line 137) | Asserts individual keys and ids | Compatible: it does not assert the exact key set. |
| `tests/app/test_member_deletion.py::_assert_refused` (lines 105, 115) | Compares the full JSON of two `GET /api/loans` calls before and after a refused deletion | Compatible: both calls are made by the same code in the same test, so both bodies carry the same additive fields with the same values. The fixture loan (`due_date` 2025-01-15) is valid, so ARC-04 is not triggered. This test does not patch `backend.app.date`, so equality depends on both calls falling on the same server date (see R-07). |
| `tests/app/test_member_deletion.py::test_02b_returned_only_loan_is_refused` (line 131) | Asserts the body equals `[]` | Compatible: no active rows, so no fields are added. |

All other `/api/loans` matches in `tests/` are `POST` issue/return calls, which are unchanged.

## Contracts and data
**`GET /api/loans` (backward-compatible extension)**
- Request: unchanged and parameterless. Unknown query parameters stay ignored, as today. No new filter parameter is added, so ER-03 is N/A.
- 200 body: a JSON array ordered by `due_date` ascending. It contains only active loans. Each element keeps the existing fields unchanged and adds two new ones:

```json
{
  "id": 7, "book_id": 1, "member_id": 1,
  "issue_date": "2025-02-14", "due_date": "2025-02-28", "return_date": null,
  "book_title": "Dune", "member_name": "Alice Wren",
  "is_overdue": true, "days_overdue": 10
}
```

- `is_overdue`: boolean, always present. `days_overdue`: non-negative integer, always present. It is `> 0` if and only if `is_overdue` is true.
- Headers: adds `Cache-Control: no-store`, because the body depends on the calendar date. CORS headers are unchanged.
- Errors: one new, narrow error response (ARC-04). If any active row has an invalid persisted `due_date`, the endpoint returns `500` with `{"error": "active loans could not be loaded"}` and no rows. This handled response is generic: it contains no stack trace, exception text or raw row data. For valid data, which is all data written through the API, status codes are unchanged (NFR-01).
- No change is requested to other error handling. A database error in `list_loans`, or any other unhandled exception, behaves exactly as today. This design gives no guarantee about stack-trace exposure for those paths: `backend/app.py` runs `app.run(debug=True, port=5000)` in its local `__main__`, where Flask's debug mode can render tracebacks.

**Other endpoints:** `POST /api/loans` (201/404/409), `POST /api/loans/<id>/return` (200/404 `{"error":"loan not found"}`/409), and books, members and health: unchanged (ER-01, NFR-01).

**Data and SQL:** no schema change and no migration. `due_date` stays as ISO `YYYY-MM-DD` `TEXT NOT NULL`. The listing SQL stays a static statement with no user input. Any SQL added in implementation must use `?` placeholders (NFR-02). No new index is needed at the current data volume, and sort order is unchanged.

**Transactions:** `GET /api/loans` is a single read-only `SELECT` on the per-request connection. It needs no explicit transaction and never commits. The issue/return transaction boundaries (single `commit` per request) are not modified. The overdue computation happens in memory after the fetch and cannot affect persisted state.

**Date and timezone boundaries:**
- One reference date per request, taken from the server process's local timezone (host `TZ`). This is the same date used to stamp `issue_date`, `due_date` and `return_date`, so a loan issued "today" can never be overdue on the same server date.
- Browser timezone and UTC no longer influence classification. This removes the UTC+05:30 one-day divergence (S01.5).
- Near midnight, a request sees either the old or the new date atomically for all rows, because `today` is read once.
- A page left open across midnight shows stale status until the next successful fetch of `/api/loans`, for example the `refreshAll()` that follows a successful issue or return, or a page reload. Other actions, and toggling the filter, do not fetch (accepted; see R-03).

**Security:** dynamic UI text keeps using `escapeHTML`. Numeric `days_overdue` is coerced to an integer before rendering, and the static strings are constants. No new input is accepted by the server.

## Risks and decisions
**Alternatives considered**

| Alt | Description | Outcome |
|---|---|---|
| A1 | UI-only: change `todayISO()` to the browser-local date and compute days in JS | Rejected. Browser-local ≠ server-local (violates Q-001 and NFR-04), and the API cannot be tested deterministically. |
| A2 | Compute in SQL (`julianday('now','localtime') - julianday(due_date)`) | Rejected. SQLite's clock cannot be patched like `backend.app.date` (REQ-06), and it risks diverging from Python `date.today()`. |
| A3 | Add a server filter `GET /api/loans?overdue=true` (400 on an invalid value) | Not adopted. The UI needs the full active list anyway for the Return dropdown, so this would add a second fetch or an unused surface plus validation (ER-03). It can be added compatibly later if a consumer needs it. |
| A4 | New endpoint `GET /api/loans/overdue` | Rejected. It duplicates the query, adds surface area, and still requires the per-row fields. |
| A5 | Persist an overdue flag/column | Rejected. It requires a migration (out of scope) and goes stale daily. |

**Significant decisions (for governance recording)**
- **ARC-01 – Server-side single overdue rule:** `list_loans` computes `is_overdue` and `days_overdue` in Python from `date.today()`, read once per request. *Rationale:* Q-001 server-local date, one definition (NFR-04), and a clock tests can patch (REQ-06).
- **ARC-02 – Additive response fields only, no query parameter:** keep the request, `WHERE`, `ORDER BY` and existing fields, and add two always-present fields. *Rationale:* DEC-002 compatibility with the smallest surface. ER-03 becomes N/A.
- **ARC-03 – Client-side in-memory overdue filter, Return dropdown independent:** the filter applies only to `#loan-list` and `#loan-count`, and `renderDeskSelects` uses the unfiltered list. The filter is not persisted. *Rationale:* REQ-04/S04.5 with no extra fetch, and it uses the Stage 1 defaults.
- **ARC-04 – `days_overdue` is 0 when not overdue; an invalid persisted `due_date` is an explicit data-integrity failure:** if any active row's `due_date` cannot be parsed, `list_loans` logs the loan id only (no raw value), returns a generic structured `500 {"error": "active loans could not be loaded"}` with no rows (no partial success), and the existing UI load-failure toast reports it without showing raw errors. Only the date-parse exceptions are handled; DB and other error handling is unchanged. *Rationale:* a stable integer type for consumers. ER-04 is unspecified, and failing visibly is preferred over a success-shaped response that would hide bad data from the overdue view. The path is unreachable for API-created data, so normal compatibility (NFR-01) is unaffected.
- **ARC-05 – `Cache-Control: no-store` on `GET /api/loans`:** *Rationale:* the body is date-dependent and must not be served stale across midnight. The header is additive and harmless to existing consumers.
- **ARC-06 – No schema migration and no changes to issue/return transactions:** *Rationale:* out of scope, and the computation is derived from existing columns.

**Risks**

| ID | Risk | Mitigation |
|---|---|---|
| R-01 | Server host TZ differs from the library's local time, so "today" differs from what the librarian expects | Accepted by Q-001 (matches issuance). Document host `TZ` in deployment notes. |
| R-02 | A test or consumer asserting the exact key set of loan objects | Inspected: `test_loan_regression.py` checks individual keys; `test_member_deletion.py` compares two responses from the same endpoint, which both carry the new fields, or asserts `[]`. The only UI consumer is updated in the same change. |
| R-03 | A UI left open across midnight shows stale classification | Accepted. Status updates on the next successful `/api/loans` fetch, for example after a successful issue or return, or a reload. A timer refresh is out of scope. |
| R-04 | Mismatch between filter count text and the Return dropdown size could confuse users | Distinct wording ("overdue" versus "active"), and the dropdown label remains "Active loan". |
| R-05 | XSS via new rendering | Only escaped strings and an integer-coerced number are interpolated, and the existing `escapeHTML` pattern is kept. |
| R-06 | Real-clock or real-DB dependence in new tests | Must patch `backend.app.date` to a controlled fixture date and `DB_FILE` to a temp file, as in `test_loan_regression.py`. No expected value may be computed from the real clock. |
| R-07 | `test_member_deletion.py::_assert_refused` uses the real clock, so its two `GET /api/loans` calls could differ in `days_overdue` if server midnight passes between them | Low likelihood (the calls are milliseconds apart). No change to that existing test is requested by this design. Stage 3 may decide whether regression runs need a controlled date for it. |
| R-08 | ARC-04 turns one bad row into a failure of the whole active-loans view | Intended: bad data is made visible rather than hidden. The log entry gives the loan id for repair, and the path is unreachable for API-created data. |
| R-09 | Information leakage through the new error path | The handled body is a fixed generic string, and the log entry contains the loan id only. Existing debug-mode behaviour for unhandled errors is unchanged and outside this story. |

**Open questions / blockers:** none. No unresolved behavioural scope.

**Read-only verification evidence (actual exit codes)**
- `sdlc-governance status STK-2` → stage 2 running, Stage 1 approval recorded with requirements hash `2dc0c932…5099ac`.
- `Get-FileHash docs\stories\STK-2\requirements.md -Algorithm SHA256` → `2DC0C932…5099AC` (matches), exit 0.
- `git --no-pager status --short` → `?? docs/stories/STK-2/`, exit 0.
- `Select-String -Path frontend\index.html -Pattern 'loan|return|filter'` → lines 83, 97-107 (IDs `loan-count`, `form-return`, `return-loan`, `return-result`, `loan-list`). PowerShell `$?` was True (exit 0).
- `Select-String -Path tests\app\test_loan_regression.py -Pattern 'def |date|monkeypatch|DB_FILE|today'` → `FIXED_TODAY = date(2025, 3, 10)`, `mock.patch.object(appmod, "date"/"DB_FILE")`. `$?` was True (exit 0).
- Scoped instructions and baseline (`Get-Content .github\instructions\*.md`, `Select-String docs\baseline-hld.md`) → `$?` was True (exit 0).
- Full read of `backend/app.py` (`list_loans` at the "Loans" section, `issue_loan`/`return_loan` use `date.today()`) and `frontend/script.js` (`todayISO`, `renderLoanList`, `renderDeskSelects`, `refreshAll`).
- Revision (validation follow-up): `grep '/api/loans'` over `tests/` → GET callers at `tests/app/test_member_deletion.py:105,115,131` and `tests/app/test_loan_regression.py:137`. `grep 'debug|except'` over `backend/` → `app.py:338 app.run(debug=True, port=5000)`. `frontend/script.js` `api()` (lines 32-43) throws on `!res.ok`, and `refreshAll()` (lines 260-274) catches with a fixed toast.
- No application tests were run (documentation stage). No application, test, config, DB, governance or integration writes were made.
