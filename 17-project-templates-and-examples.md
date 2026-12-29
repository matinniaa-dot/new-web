# Project Templates & Practical Examples

## A. Project brief
```yaml
product_type: destination-platform
primary_audiences: [visitors, families, pass_holders, staff]
primary_journeys:
  - discover_experience
  - check_live_conditions
  - buy_date_specific_ticket
  - reserve_lesson
  - retrieve_booking
mvp:
  - destination_content
  - ticketing_integration
  - live_status
  - responsive_accessible_ui
out_of_scope:
  - custom_payment_processor
  - native_mobile_app
success_metrics:
  - booking_completion_rate
  - support_contact_rate
  - ticket_retrieval_success
constraints:
  - seasonal_peak_traffic
  - live_data_provider_dependency
```

## B. Architecture decision record (ADR)
```markdown
# ADR-001: Booking integration strategy
Status: Proposed
Context: The operator already uses an external reservation platform.
Options:
1. Link out to provider
2. Embedded hosted checkout
3. Server-to-server API integration
Decision: [select after provider capability and risk review]
Consequences: [fees, UX, data ownership, support, reconciliation]
Security/privacy: [tokens, PII, consent, retention]
Rollback: [fallback flow]
Evidence: [docs, test environment, owner]
```

## C. Feature definition
```markdown
Feature: Date-specific lift ticket
User story: As a visitor, I want to select a valid date and ticket category
so I can purchase admission for my trip.
Acceptance:
- Only sellable dates and categories are offered.
- Price and capacity are revalidated server-side at checkout.
- Timezone and cutoff rules are explicit.
- Duplicate submissions do not create duplicate orders.
- Confirmation and ticket retrieval work after email failure.
Failure cases: capacity conflict, payment timeout, provider outage, refund.
```

## D. Pull request checklist
- [ ] Scope matches approved brief.
- [ ] No unrelated generated or lockfile churn.
- [ ] Server validation and authorization checked.
- [ ] Data migrations reviewed.
- [ ] Tests added for success and failure paths.
- [ ] Accessibility and responsive behavior checked.
- [ ] Secrets and personal data not exposed.
- [ ] Observability and rollback considered.
- [ ] Evidence and known limitations included.

## E. Handoff template
```markdown
## Delivered
## Files/modules changed
## Architecture decisions
## Setup and configuration
## Run / test / build
## Deploy / rollback / restore
## Verification evidence
## Known limitations and risks
## Human approvals or external dependencies
## Recommended next work
```

## F. Small end-to-end example: rental reservation
1. Collect participant details with field-level validation.
2. Query equipment categories and availability for selected location/date.
3. Explain included equipment, exclusions, pickup/delivery and cutoff.
4. Server validates inventory and creates an expiring hold transactionally.
5. Server calculates final price and creates payment intent.
6. Verified provider webhook confirms payment idempotently.
7. Booking confirmation is persisted; email/SMS is attempted asynchronously.
8. Staff can retrieve the reservation and record fitting/substitution/return.
9. Cancellation/refund releases inventory exactly once.
10. Tests cover duplicate requests, unavailable size, concurrent last item, delayed webhook, provider timeout and cancellation retry.
