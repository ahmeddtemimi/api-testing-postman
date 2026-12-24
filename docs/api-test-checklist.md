# API Test Checklist — qa-bug-tracker

Manual checks executed in Postman against a local qa-bug-tracker instance with
seeded demo data. Each check maps to a request in
`postman/qa-bug-tracker.postman_collection.json`; the request description carries
the full expected response. Mark **Status** Pass / Fail / Blocked per run and note
the build/date in the sign-off table.

## Authentication

| # | Endpoint | Scenario | Expected result | Status |
| --- | --- | --- | --- | --- |
| 1 | `POST /api/auth/login` | Valid QA credentials | 200, `{ user }` role QA, `qa_session` cookie set | |
| 2 | `POST /api/auth/login` | Valid DEVELOPER / ADMIN credentials | 200, correct role returned | |
| 3 | `POST /api/auth/login` | Wrong password | 401, generic "Invalid email or password" | |
| 4 | `POST /api/auth/login` | Unknown email | 401, same generic message (no enumeration) | |
| 5 | `POST /api/auth/login` | Invalid email format | 422 with field details | |
| 6 | `GET /api/auth/me` | With session cookie | 200, current user | |
| 7 | `GET /api/auth/me` | Without session cookie | 401 UNAUTHORIZED | |
| 8 | `POST /api/auth/logout` | Then call `/api/auth/me` | 200 on logout, 401 afterwards | |

## Projects, dashboard, users

| # | Endpoint | Scenario | Expected result | Status |
| --- | --- | --- | --- | --- |
| 9 | `GET /api/projects` | Authenticated | 200, seeded projects listed | |
| 10 | `GET /api/projects/:id` | Known / unknown id | 200 with project / 404 NOT_FOUND | |
| 11 | `POST /api/projects` | As QA or ADMIN, valid key | 201, project created | |
| 12 | `POST /api/projects` | As DEVELOPER | 403 FORBIDDEN | |
| 13 | `POST /api/projects` | Invalid key format | 422 with key-format detail | |
| 14 | `GET /api/dashboard` | Authenticated | 200, totals, bugs by status/severity, pass rate | |
| 15 | `GET /api/dashboard` | Without session | 401, no data leaked | |
| 16 | `GET /api/users` | Authenticated | 200, users with roles (no password data) | |

## Bugs

| # | Endpoint | Scenario | Expected result | Status |
| --- | --- | --- | --- | --- |
| 17 | `GET /api/bugs` | No filters | 200, all seeded bugs | |
| 18 | `GET /api/bugs?status=NEW` | Status filter | 200, only NEW bugs | |
| 19 | `GET /api/bugs?severity=CRITICAL&search=checkout` | Combined filters | 200, matching bugs only | |
| 20 | `GET /api/bugs?status=NOT_A_STATUS` | Invalid filter value | 422, unknown values rejected | |
| 21 | `GET /api/bugs/:id` | Known / unknown id | 200 with bug detail / 404 | |
| 22 | `POST /api/bugs` | Valid payload as QA | 201, status NEW, fields stored | |
| 23 | `POST /api/bugs` | Missing title | 422 with field-level details | |
| 24 | `POST /api/bugs` | Malformed JSON body | 400 BAD_REQUEST | |
| 25 | `PATCH /api/bugs/:id` | Update severity/priority | 200, updated bug | |
| 26 | `PATCH /api/bugs/:id` | Empty body | 422, "at least one field" | |
| 27 | `POST /api/bugs/:id/comments` | Valid / empty comment | 201 with comment / 422 | |

## Bug lifecycle

| # | Endpoint | Scenario | Expected result | Status |
| --- | --- | --- | --- | --- |
| 28 | `POST /api/bugs/:id/transition` | NEW → TRIAGED as QA | 200, status TRIAGED | |
| 29 | `POST /api/bugs/:id/transition` | TRIAGED → IN_PROGRESS | 200 | |
| 30 | `POST /api/bugs/:id/transition` | IN_PROGRESS → FIXED as DEVELOPER | 200 | |
| 31 | `POST /api/bugs/:id/transition` | FIXED → VERIFIED as QA | 200 | |
| 32 | `POST /api/bugs/:id/transition` | VERIFIED → CLOSED as QA | 200 | |
| 33 | `POST /api/bugs/:id/transition` | FIXED → REOPENED as QA | 200, status REOPENED | |
| 34 | `POST /api/bugs/:id/transition` | DEVELOPER tries VERIFIED | 403, no state change | |
| 35 | `POST /api/bugs/:id/transition` | QA tries FIXED | 403, no state change | |
| 36 | `POST /api/bugs/:id/transition` | Illegal jump NEW → VERIFIED | Rejected, error lists allowed transitions | |
| 37 | `POST /api/bugs/:id/transition` | Invalid status value `DONE` | 422 | |

## Test cases and executions

| # | Endpoint | Scenario | Expected result | Status |
| --- | --- | --- | --- | --- |
| 38 | `GET /api/test-cases` | With status/priority filters | 200, filtered list | |
| 39 | `GET /api/test-cases/:id` | Known id | 200 with executions + linked bugs | |
| 40 | `POST /api/test-cases` | Valid payload as QA (code `TC-101`) | 201 | |
| 41 | `POST /api/test-cases` | As DEVELOPER | 403 FORBIDDEN | |
| 42 | `POST /api/test-cases` | Invalid code format | 422 | |
| 43 | `PATCH /api/test-cases/:id` | Update priority/status | 200 | |
| 44 | `POST /api/test-cases/:id/executions` | PASS as QA | 201, executedBy = QA user | |
| 45 | `POST /api/test-cases/:id/executions` | FAIL with linkedBugId | 201, linked bug summary included | |
| 46 | `POST /api/test-cases/:id/executions` | BLOCKED with notes | 201 | |
| 47 | `POST /api/test-cases/:id/executions` | As DEVELOPER | 403 FORBIDDEN | |
| 48 | `POST /api/test-cases/:id/executions` | Invalid result `PASSED` | 422 | |

## Sign-off

| Run date | Build / commit | Tester | Pass | Fail | Blocked | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| | | | | | | |

Related test cases: TC-API-01 (401), TC-API-02 (400/422), TC-API-03 (403),
TC-API-04 (404 / illegal transition) in
[qa-test-documentation](https://github.com/ahmeddtemimi/qa-test-documentation).
