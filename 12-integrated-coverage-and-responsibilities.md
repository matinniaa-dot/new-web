# Integrated coverage map and responsibility boundaries

This reference consolidates the two supplemental user-provided checklists with the existing New Web references. It is intentionally not a second copy of the 58-area map. Repeated topics are mapped to their primary home so the skill has one authoritative treatment for each subject.

## 1. Consolidated coverage crosswalk

| Supplemental checklist topic | Primary location in this skill | What belongs there |
|---|---|---|
| Business strategy, product management, business models, ROI, KPIs, MVP | `SKILL.md` workflow 1; `01-product-research-ia.md` | Goals, audiences, value proposition, revenue model, scope, costs, risks, success metrics |
| Market and user research, personas, JTBD, journey maps | `01-product-research-ia.md` | Interviews, competitor analysis, behavioral evidence, segmentation, hypotheses |
| IA, taxonomy, sitemap, navigation, search/filter | `01-product-research-ia.md`; `11-comprehensive-multi-module-websites.md` | Global and module-level information architecture |
| UX, UI, interaction, responsive, accessibility, design system, brand | `02-ux-ui-design.md` | Flows, wireframes, visual language, states, WCAG, RTL-aware components |
| Content strategy, UX writing, product data, editorial workflow | `07-content-i18n-seo.md`; reference 11 | Content models, product copy, page blocks, media, approvals, publishing |
| Frontend, backend, software engineering, computer science, APIs, data | `03-frontend-engineering.md`; `04-backend-api-data.md` | Implementation, contracts, validation, persistence, search, concurrency |
| Hosting, Linux, hardware, networking, cloud, DevOps, performance | `05-platform-infrastructure-devops.md`; `09-testing-accessibility-performance.md` | Runtime, DNS/TLS, CI/CD, capacity, media delivery, real device constraints |
| PIM, pricing, cart, checkout, payments, OMS, WMS, shipping, finance | `06-commerce-and-business-modules.md` | Optional commerce domain and its invariants |
| CRM, admin, identity, membership, booking, service workflows, support | `11-comprehensive-multi-module-websites.md`; references 04 and 06 | Shared accounts, permissions, service modules, operational workflows |
| Security, fraud, privacy, legal and compliance | `08-security-privacy-compliance.md` | Threat modeling, access control, payment security, privacy, jurisdictional review |
| Technical/content SEO, digital marketing, CRO, analytics/BI | `07-content-i18n-seo.md` | Search visibility, campaigns, measurement, experimentation |
| QA, SRE, monitoring, project management, documentation, migration | `09-testing-accessibility-performance.md`; `10-project-delivery-operations.md` | Test strategy, observability, incident response, handoff, continuity |
| AI-assisted development and AI-powered product features | `SKILL.md` AI capability boundaries; references 04, 08, 10 | Repository analysis, tool use, evaluation, prompt-injection defense, human approval |

## 2. Optional commerce specialist workflows

Enable only those needed by the actual business model:
- **Catalog/PIM:** simple, variable, physical, digital, configurable, and bundled items; SKU, GTIN, attributes, variants, units, media, documents, lifecycle, bulk import/export.
- **Pricing:** base and promotional prices, customer tiers, B2B/wholesale pricing, quantity breaks, MOQ, coupons, tax, shipping, rounding, currency conversion, price history, and server-side authority.
- **Cart and checkout:** guest/member carts, merge-on-login, repricing and inventory recheck, address and delivery, transparent totals, abandoned/expired carts, duplicate-order prevention.
- **Payments:** server-created payment intents, correct currency units, provider verification, callback/webhook signature or authenticity checks, idempotency, duplicate and delayed events, refunds, reconciliation, sandbox testing.
- **Order and fulfillment:** order state machine, invoice, cancellation, split orders, inventory reservation, multiple warehouses, backorders, shipping quotes, tracking, returns, partial fulfillment.
- **Operations:** role-based administration, CRM, accounting, customer support, fraud review, reporting, audit trails.
- **Specialized models:** marketplace and seller settlement; recurring subscriptions; secure digital delivery; wholesale RFQ and credit; multi-branch/POS; omnichannel; international sales and logistics.

### Financial and concurrency invariants
- Represent money using integer minor units or a decimal type with explicit currency; never use binary floating-point for authoritative financial values.
- Define whether entered amounts are Rial, Toman, or another currency and convert only at explicit boundaries.
- Treat inventory as a concurrent resource. Use transactions, conditional updates, locks, or a suitable reservation model to prevent overselling.
- Make payment and order side effects idempotent. Verify payment with the provider server-to-server; browser return pages are not proof of settlement.
- Persist immutable order-time price/tax/shipping snapshots and retain auditability for adjustments and refunds.

## 3. Non-commerce modules for complete websites

Select modules according to audience and operations:
- Corporate/service pages, locations, projects, case studies, careers, partnerships, press resources.
- Editorial CMS: articles, news, guides, events, galleries, reusable page blocks, author/editor/reviewer roles, drafts, scheduling, versioning, preview, rollback.
- Online services: dynamic forms, applications, quote calculators, document submission, request tracking, workflows, deadlines, and user dashboards.
- Booking/ticketing: date/time, capacity, availability, QR tickets, group bookings, cancellation/refunds, class/rental reservations, memberships and passes.
- Unified portal: individual or organization accounts, teams, roles, SSO when needed, profile, preferences, documents, active tickets, orders, bookings, and request history.
- Communications: contact forms, ticketing, knowledge base, chat, email/SMS/messaging, lead management, notification preferences, spam controls, escalation to a human.
- Global search: index pages, services, articles, events, products, and documents while enforcing authorization rules.
- Media: image/video/audio library, responsive derivatives, thumbnails, streaming, subtitles, object storage, CDN, licensing, and controlled downloads.
- Maps and live status: map layers/routes, operational status, weather or transport feeds, clear timestamps and fallback when data is stale or unavailable.
- PWA/realtime: installability, offline behavior, synchronization, WebSocket/SSE, push; only where user value justifies complexity.

## 4. Localization and Persian-language implementation notes

These are engineering checks, not assumptions that every project is Persian-only:
- Normalize Persian and Arabic forms of Yeh and Kaf consistently; handle half-space/ZWNJ in search, sorting, validation, and content.
- Test mixed-direction strings containing Latin brand names, URLs, tracking codes, phone numbers, prices, dates, and punctuation.
- Keep canonical money representation unambiguous; explicitly label Rial/Toman and avoid double conversion between frontend, API, database, and payment provider.
- If Jalali calendar support is required, define display/input conversion and timezone rules; store timestamps in a consistent canonical form.
- Verify local payment, tax, invoicing, consumer, privacy, delivery, and licensing requirements from current authoritative sources for the target jurisdiction.

## 5. Human responsibilities and AI boundaries

AI may produce much of the software, design drafts, copy, analysis, documentation, tests, and automation. The following often require a human, an external provider, physical access, or explicit authorization:
- Domain, hosting, payment-provider, messaging, and other account ownership or identity verification.
- Contracts, licenses, regulatory permits, legal interpretation, and final financial/legal approval.
- Budget, business priorities, pricing policy, risk acceptance, and other accountable business decisions.
- Product photography, physical equipment, barcode/POS devices, warehouse setup, packing, dispatch, and real-world customer support.
- Testing on physical devices and networks, user research with actual customers, and validation of real operational workflows.
- Final approval of production changes, data deletion, access changes, sending communications, charging/refunding money, or changes with material legal/financial impact.

The AI must name the dependency, prepare what it can, and request the appropriate human action or approval. It must never imply that a real-world task was completed merely because it generated code or instructions.

## 6. Delivery sequence for a complex multi-module website

1. Strategy, audience research, requirements, scope, and IA.
2. Journeys, wireframes, visual direction, and design system.
3. Technology selection, CMS/content modeling, data ownership, and integration contracts.
4. Content and media production in parallel with implementation preparation.
5. Shared frontend shell, navigation, content pages, and editorial workflows.
6. Add transactional modules (store, booking, ticketing, payment, fulfillment) only as required.
7. Integrate identity, CRM, accounting, messaging, search, and analytics.
8. Run SEO, accessibility, performance, security, operational, and end-to-end checks.
9. Soft launch, monitor, resolve defects, and maintain rollback readiness.
10. Optimize from measured evidence and expand in controlled phases.

This sequence is a planning pattern, not a rigid waterfall. Parallelize independent work and adapt to risk, team size, and delivery constraints.


## 3. New specialist playbooks (v2.1)
- **Destination/resort platforms:** `13-destination-resort-platforms.md` — destination discovery, trip planning, tickets, capacity, rentals, lessons, lodging, packages, live status, maps/webcams, guest accounts and seasonal operations.
- **Technical implementation examples:** `14-technical-playbooks.md` — API contracts, relational data, transactional capacity, payment/webhook idempotency, frontend states, security, performance and deployment.
- **Acceptance and release evidence:** `15-acceptance-quality-gates.md` — measurable gates from discovery through handoff, severity policy and verification evidence.
- **Tool orchestration:** `16-tool-execution-workflow.md` — inspect, baseline, plan, incremental execution, verification, safe tool use and completion reporting.
- **Reusable project artifacts:** `17-project-templates-and-examples.md` — project brief, ADR, feature acceptance, PR checklist, handoff and rental booking example.

These references deepen the existing 58-area foundation. They do not create duplicate numbered knowledge areas or replace the specialist references.
