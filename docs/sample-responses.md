# Sample Responses — qa-bug-tracker API

Example JSON responses, consistent with the route handlers in qa-bug-tracker.
These are **examples** captured from the seeded demo data shape — ids and
timestamps will differ on your local run. Every error uses the same shape:
`{ "error": { "code", "message", "details" } }`.

## Login success — `POST /api/auth/login` → 200

Also sets the `qa_session` httpOnly cookie (JWT, 7 days).

```json
{
  "user": {
    "id": "cm4xample0001",
    "name": "Sara Quality",
    "email": "qa@demo.local",
    "role": "QA"
  }
}
```

## Login failure — `POST /api/auth/login` → 401

Same response for a wrong password and for an unknown email.

```json
{
  "error": {
    "code": "UNAUTHORIZED",
    "message": "Invalid email or password"
  }
}
```

## Validation error — `POST /api/bugs` (missing title) → 422

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Request validation failed",
    "details": [
      { "path": "title", "message": "Required" }
    ]
  }
}
```

## Malformed JSON — `POST /api/bugs` → 400

```json
{
  "error": {
    "code": "BAD_REQUEST",
    "message": "Request body must be valid JSON"
  }
}
```

## Forbidden role — DEVELOPER verifying a fix → 403

```json
{
  "error": {
    "code": "FORBIDDEN",
    "message": "Role DEVELOPER cannot move a bug to VERIFIED"
  }
}
```

## Not found — `GET /api/bugs/nonexistent-id` → 404

```json
{
  "error": {
    "code": "NOT_FOUND",
    "message": "Bug not found"
  }
}
```

## Create bug — `POST /api/bugs` → 201

```json
{
  "bug": {
    "id": "cm4xample1001",
    "title": "Checkout total excludes shipping when promo code is applied",
    "description": "Order total at checkout omits the shipping fee when a percentage promo code is applied, while the confirmation email includes it.",
    "stepsToReproduce": "1. Add a product over $50 to the cart.\n2. Go to checkout, standard shipping.\n3. Apply promo SAVE10.\n4. Compare displayed total with confirmation email.",
    "expectedBehaviour": "Displayed total = subtotal - discount + shipping, matching the email.",
    "actualBehaviour": "Displayed total omits the $6.99 shipping fee.",
    "severity": "CRITICAL",
    "priority": "P1",
    "status": "NEW",
    "environment": "Chrome 131, macOS",
    "projectId": "cm4xample2001",
    "reporterId": "cm4xample0001",
    "assigneeId": null,
    "createdAt": "2026-12-23T14:15:00.000Z",
    "updatedAt": "2026-12-23T14:15:00.000Z"
  }
}
```

## Transition — `POST /api/bugs/:id/transition` → 200

```json
{
  "bug": {
    "id": "cm4xample1001",
    "title": "Checkout total excludes shipping when promo code is applied",
    "status": "TRIAGED",
    "severity": "CRITICAL",
    "priority": "P1",
    "updatedAt": "2026-12-23T14:20:00.000Z"
  }
}
```

(Fields abbreviated for readability; the API returns the full bug object.)

## Illegal transition — NEW → VERIFIED

Rejected with an error naming the allowed transitions from the current status,
for example: "Cannot move a bug from NEW to VERIFIED. Allowed: TRIAGED, CLOSED".

## Dashboard — `GET /api/dashboard` → 200

```json
{
  "dashboard": {
    "totalBugs": 10,
    "openBugs": 6,
    "bugsByStatus": {
      "NEW": 3,
      "TRIAGED": 1,
      "IN_PROGRESS": 2,
      "FIXED": 1,
      "VERIFIED": 1,
      "CLOSED": 2
    },
    "bugsBySeverity": {
      "CRITICAL": 2,
      "MAJOR": 4,
      "MINOR": 3,
      "TRIVIAL": 1
    },
    "testCases": {
      "total": 12,
      "active": 11,
      "executed": 9,
      "passed": 7,
      "passRate": 78
    },
    "recentBugs": [
      {
        "id": "cm4xample1001",
        "title": "Checkout total excludes shipping when promo code is applied",
        "status": "NEW",
        "severity": "CRITICAL",
        "updatedAt": "2026-12-23T14:15:00.000Z",
        "project": { "key": "SHOP" },
        "assignee": null
      }
    ],
    "recentExecutions": [
      {
        "id": "cm4xample3001",
        "result": "FAIL",
        "createdAt": "2026-12-23T14:10:00.000Z",
        "testCase": {
          "id": "cm4xample4001",
          "code": "TC-101",
          "title": "Promo code SAVE10 applies a 10% discount"
        },
        "executedBy": { "name": "Sara Quality" }
      }
    ]
  }
}
```

## Record execution — `POST /api/test-cases/:id/executions` → 201

```json
{
  "execution": {
    "id": "cm4xample3001",
    "result": "FAIL",
    "notes": "Total excludes shipping with SAVE10; see linked bug.",
    "testCaseId": "cm4xample4001",
    "executedById": "cm4xample0001",
    "linkedBug": {
      "id": "cm4xample1001",
      "title": "Checkout total excludes shipping when promo code is applied",
      "status": "NEW",
      "severity": "CRITICAL"
    },
    "createdAt": "2026-12-23T14:10:00.000Z"
  }
}
```
