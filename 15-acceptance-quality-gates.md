# Acceptance Criteria, Verification & Quality Gates

## Principle
A task is complete only when its observable acceptance criteria are met and evidence is recorded. “Implemented”, “looks good” or “tests should pass” are not evidence.

## Gate 0 — Discovery ready
Required evidence:
- Named user groups and top journeys.
- Scope, exclusions, assumptions, constraints and dependencies.
- Functional and non-functional requirements.
- Risks, source-of-truth owners and success metrics.
- MVP boundary and acceptance criteria approved by the requester/product owner.

Exit: no unresolved ambiguity that would materially change architecture, cost, safety or user journey.

## Gate 1 — Design ready
Required evidence:
- Sitemap and key flows.
- Responsive wireframes/prototype for critical journeys.
- Component states: focus, hover, disabled, loading, empty, error, success and offline where relevant.
- Content model and localization decisions.
- Accessibility review of structure, contrast, keyboard and form behavior.

Exit: critical journeys are understandable and reviewable before implementation.

## Gate 2 — Architecture ready
Required evidence:
- Architecture diagram or written component map.
- ADRs for material technology choices.
- Data ownership/source-of-truth matrix.
- Data model, API contracts and trust boundaries.
- Threat model and privacy/data-retention review.
- Integration failure and recovery strategy.

Exit: no unresolved critical design issue around money, identity, authorization, inventory/capacity or personal data.

## Gate 3 — Implementation ready
Required evidence:
- Code follows repository conventions and has reviewable scope.
- Server-side validation and authorization are implemented.
- Loading, empty, error, timeout, retry and offline states are handled as applicable.
- Logging is useful and avoids secrets/personal data leakage.
- Migrations, feature flags and rollback compatibility are addressed.

Exit: code review complete and no known critical/high-severity defect left unexplained.

## Gate 4 — Test ready
Minimum test layers selected by risk:
- Unit tests for deterministic business rules.
- Integration tests for persistence, transactions and provider adapters.
- Contract tests for external APIs/webhooks.
- End-to-end tests for critical user journeys.
- Accessibility checks and manual keyboard/screen-reader spot checks.
- Responsive/cross-browser checks for supported targets.
- Performance tests against declared budgets.
- Security tests for authentication, authorization and common web risks.

Required negative tests include invalid input, unauthorized access, boundary values, duplicate submission, concurrency, provider timeout, retry, stale data and partial failure where applicable.

Exit: all required tests run; results, failures, skipped tests and limitations are recorded. No silent skip.

## Gate 5 — Release ready
- Production configuration and secrets verified.
- Database migrations and backup status verified.
- Smoke tests and health checks pass.
- Monitoring, error alerts and on-call/operational owner identified.
- Rollback and restore instructions rehearsed or verified.
- Content, legal notices, consent and third-party licenses reviewed.
- Human approval obtained for production changes and material business/legal decisions.

Exit: explicit release approval, not model self-approval.

## Gate 6 — Handoff/operations ready
- What changed, release identifier and architecture decisions.
- Setup, run, test, deploy, rollback and restore instructions.
- Known limitations, unresolved risks and follow-up backlog.
- Operational owners, dashboards, alerts and incident runbook.
- Data export/retention and support escalation documented.

## Severity policy
- Critical: exploit, data loss, unauthorized financial action, safety-critical misinformation or core journey unavailable. Block release.
- High: major journey broken, privilege boundary failure, serious data integrity or payment/inventory inconsistency. Block release.
- Medium: important degradation with workaround. Release only with owner and plan.
- Low: cosmetic/minor issue. Track in backlog.

## Evidence format
For each check record: command/test name, environment, date/time, result, relevant output/artifact, known limitation and reviewer. Distinguish automated checks from manual review. Never invent a passing result.
