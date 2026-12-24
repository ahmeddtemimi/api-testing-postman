# API Testing with Postman — qa-bug-tracker

Manual API testing of [qa-bug-tracker](https://github.com/ahmeddtemimi/qa-bug-tracker),
a bug-tracking and test-management application I built with Next.js, TypeScript,
Prisma and PostgreSQL/SQLite. This repository contains the Postman collection I use
to test its 14 REST endpoints by hand: authentication, role-based permissions, bug
lifecycle transitions, validation errors, and test-case executions — including the
negative cases (401, 403, 400, 404, 422).

## What's inside

| File | Purpose |
| --- | --- |
| `postman/qa-bug-tracker.postman_collection.json` | Postman collection (v2.1), 52 requests in 6 folders |
| `postman/local.postman_environment.json` | Local environment (`baseUrl` + id placeholders) |
| `docs/api-test-checklist.md` | Manual checklist: 48 checks with expected results |
| `docs/sample-responses.md` | Example JSON responses (success and error shapes) |

## How to use

1. Run qa-bug-tracker locally (see its README) — it serves on `http://localhost:3000`.
2. In Postman: **Import** both JSON files from the `postman/` folder and select the
   *qa-bug-tracker local* environment.
3. Run a **Login** request first. Authentication is a JWT in the httpOnly
   `qa_session` cookie; Postman stores the cookie and sends it with later requests.
4. Run **List projects** / **List bugs** / **List test cases** and paste real ids into
   the `projectId`, `bugId` and `testCaseId` environment variables.
5. Work through the folders. Every request description states the expected status
   code and response, so each send is a check. The
   [checklist](docs/api-test-checklist.md) is the record sheet.

## Demo accounts (seeded)

| Role | Email | Password |
| --- | --- | --- |
| ADMIN | `admin@demo.local` | `Admin123!` |
| QA | `qa@demo.local` | `Qa123456!` |
| DEVELOPER | `dev@demo.local` | `Dev123456!` |

Switching accounts is how the permission checks work: for example, a DEVELOPER
session gets `403` when verifying a fix or creating a test case, and a QA session
gets `403` when marking a bug `FIXED`. Only ADMIN/QA create projects, test cases
and executions.

## API behaviour under test

- **Auth:** JWT session cookie; wrong credentials return a generic `401`
  ("Invalid email or password") so accounts cannot be enumerated.
- **Validation:** zod schemas on every payload; invalid input returns `422` with
  field-level details, malformed JSON returns `400`.
- **Errors:** one consistent shape — `{ "error": { "code", "message", "details" } }`.
- **Bug lifecycle:** `NEW → TRIAGED → IN_PROGRESS → FIXED → VERIFIED → CLOSED`,
  plus `REOPENED`; illegal jumps and wrong-role transitions are rejected.
- **Enums:** severity `CRITICAL/MAJOR/MINOR/TRIVIAL`, priority `P1–P4`,
  execution results `PASS/FAIL/BLOCKED`.

This collection complements the manual test documentation in
[qa-test-documentation](https://github.com/ahmeddtemimi/qa-test-documentation)
(TC-API-01 to TC-API-04 cover the same negative cases at test-case level).

## Honesty note

This is **manual** API testing with Postman, of my own portfolio application,
run locally against seeded demo data. It demonstrates how I design and execute
API checks — happy paths, permission boundaries and error handling. It is not
test automation, and no production system was tested.

## Author

Ahmed Temimi — Junior QA Analyst / Manual Software Tester, Montréal.
[GitHub](https://github.com/ahmeddtemimi) ·
[LinkedIn](https://www.linkedin.com/in/ahmed-temimi)
