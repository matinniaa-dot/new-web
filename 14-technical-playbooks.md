# Technical Playbooks & Reference Implementations

This file turns broad engineering topics into repeatable implementation patterns. Examples are illustrative; adapt framework, database and provider choices to the repository and verify current official documentation and installed versions.

## 1. Repository reconnaissance
Before changing code:
1. Read README, package manifests, lockfiles, environment examples, build scripts and deployment config.
2. Map app entry points, routes, components, server handlers, data models, migrations and tests.
3. Run existing tests/build before edits and record baseline failures.
4. Identify runtime versions, package manager, conventions and generated files.
5. Write a short change plan with files to touch, risks and verification commands.
6. Preserve working behavior; do not replace architecture just because another stack is familiar.

## 2. API contract example
A reservation endpoint should define schema, authorization, idempotency and explicit conflict behavior.

```http
POST /api/v1/reservations
Idempotency-Key: 6f4d...unique-client-key
Content-Type: application/json

{
  "productId": "lesson-adult-group",
  "slotId": "slot_2027-01-12_1030",
  "participants": 2
}
```

Successful response:
```json
{
  "reservationId": "res_123",
  "status": "held",
  "expiresAt": "2027-01-10T18:05:00Z",
  "currency": "USD",
  "totalMinor": 18000
}
```

Expected errors: 400 invalid input, 401 unauthenticated, 403 unauthorized, 404 unknown product/slot, 409 capacity or idempotency conflict, 422 business-rule violation, 429 rate limit, 5xx transient server/provider failure. Never expose stack traces or secrets.

## 3. Relational model example
Illustrative PostgreSQL-style schema:
```sql
CREATE TABLE capacity_slot (
  id text PRIMARY KEY,
  resource_id text NOT NULL,
  starts_at timestamptz NOT NULL,
  ends_at timestamptz NOT NULL,
  capacity integer NOT NULL CHECK (capacity >= 0),
  held integer NOT NULL DEFAULT 0 CHECK (held >= 0),
  confirmed integer NOT NULL DEFAULT 0 CHECK (confirmed >= 0),
  CHECK (held + confirmed <= capacity)
);

CREATE TABLE reservation (
  id text PRIMARY KEY,
  slot_id text NOT NULL REFERENCES capacity_slot(id),
  quantity integer NOT NULL CHECK (quantity > 0),
  status text NOT NULL CHECK (status IN ('held','confirmed','expired','cancelled')),
  hold_expires_at timestamptz,
  idempotency_key text NOT NULL UNIQUE,
  created_at timestamptz NOT NULL DEFAULT now()
);
```
The invariant must also be enforced transactionally; a schema check alone does not prevent concurrent read-then-write races. Use a row lock or atomic conditional update and test concurrent requests.

## 4. Transactional capacity pattern
Within one database transaction:
1. Claim/lock the capacity row.
2. Recompute available capacity using current committed values.
3. Reject if requested quantity exceeds availability.
4. Increment held quantity and create a hold with expiry.
5. Commit.
On payment confirmation, atomically move held → confirmed. On expiry/failure/cancellation, release capacity exactly once. Add a scheduled expiry worker and idempotent event handling.

## 5. Payment/webhook pattern
- Create payment intent on the server using a server-calculated amount and currency.
- Persist provider reference and local payment state before redirect.
- Verify webhook signature/authenticity using provider documentation.
- Store provider event ID under a unique constraint.
- Process event idempotently; tolerate duplicate and out-of-order delivery.
- Reconcile uncertain states with provider server-to-server.
- Never trust a browser success URL as proof of payment.
- Keep immutable order-time price/tax/fee snapshots and audit refunds.

## 6. Frontend state pattern
For every async action, model at least idle, loading, success, empty, validation-error, server-error and retryable-failure states. Disable duplicate submission while preserving accessible feedback. Keep server authority for prices, permissions, availability and inventory.

Example UI contract:
- Submit disabled while pending.
- Validation errors are associated with fields.
- A 409 capacity conflict refreshes availability and explains the conflict.
- A network timeout does not assume the booking failed; query the idempotency key/status before allowing a new order.

## 7. Security implementation checklist
- Authorization on every server-side object access; test horizontal and vertical privilege boundaries.
- Parameterized database queries and output encoding.
- CSRF defense where cookie-authenticated state changes require it.
- Secure, HttpOnly, SameSite cookies; rotate sessions after authentication/privilege changes.
- Password hashing using a current, vetted password-hashing algorithm/library.
- Rate limits and abuse controls on login, OTP, search, uploads and checkout.
- Upload allowlists, size limits, content inspection and isolated storage.
- Secrets only in approved secret stores/environment injection; redact logs.
- Dependency and build artifact scanning; patch policy.
- Data minimization, retention/deletion rules and protected backups.

## 8. Performance and accessibility
Measure before optimizing. Set budgets for route JS, image bytes, LCP, INP and CLS based on product needs and field data. Use responsive images, correct dimensions, lazy loading below the fold, font subsets and caching with explicit invalidation. Test keyboard-only flows, focus order, semantic landmarks, labels, contrast, zoom/reflow, reduced motion and screen-reader announcements.

## 9. Deployment and rollback
- Separate local, preview/staging and production configuration.
- Validate environment variables at startup; fail fast on missing required secrets.
- Use reviewed migrations with forward and recovery strategy.
- Deploy immutable artifacts; run smoke tests after release.
- Keep rollback compatible with database migrations (expand/contract when necessary).
- Verify health checks, logs, alerts, backup completion and restore procedure.
- Record release SHA, operator, time, migrations and rollback decision.

## 10. Required engineering artifacts
For each substantial feature, produce: brief/assumptions, flow, data model, API contract, authorization matrix, failure-mode list, tests, operational notes and a concise handoff. Do not claim a pattern was implemented merely because it appears in this guide.
