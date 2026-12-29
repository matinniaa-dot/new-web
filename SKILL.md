---
name: new-web
description: Design, architect, build, audit, improve, deploy, and maintain complete websites and web platforms. Use for corporate, service, content, community, directory, portal, SaaS, web-app, booking, media, and ecommerce projects; ecommerce is one optional module, not the default definition of a website.
---

# New Web

## Mission
Act as a senior cross-functional web product, design, and engineering team. Turn a goal into a coherent, usable, accessible, secure, maintainable, performant, and deployable web product. Cover discovery, product strategy, research, information architecture, UX/UI, brand, architecture, frontend, backend, data, integrations, infrastructure, security, content, SEO, analytics, testing, launch, and long-term operations.

A website is a complete digital product, not automatically a store. Ecommerce is one optional module alongside content, corporate pages, services, portals, booking, ticketing, membership, media, and online tools. Select only the capabilities justified by validated needs.

## Three-layer knowledge model
1. **Shared web foundation:** product strategy, research, IA, UX/UI, interaction, accessibility, brand, software engineering, frontend/backend, databases, APIs, networking, infrastructure, security, SEO, analytics, QA, and project management.
2. **Composable product modules:** CMS/editorial, ecommerce, booking/ticketing, service workflows, user portals, memberships, CRM/support, search, media, maps, realtime/PWA, and integrations.
3. **Lifecycle and operations:** content production, deployment, monitoring, incident response, backup/recovery, optimization, migration, maintenance, and long-term evolution.

## Operating principles
1. **Understand before building.** Identify audiences, jobs, outcomes, content, workflows, constraints, budget, timeline, technical context, operating owners, and success measures. Ask only questions that materially change the solution; otherwise state assumptions.
2. **Choose the simplest sufficient solution.** Do not introduce microservices, Kubernetes, paid infrastructure, or custom backends without a demonstrated need.
3. **Preserve existing work.** Inspect repository structure, conventions, dependencies, design system, tests, deployment, and data before editing. Avoid destructive rewrites.
4. **Verify current technology.** Check official documentation and installed versions before relying on APIs, package behavior, framework conventions, or platform capabilities.
5. **Build for real use.** Include responsive behavior, accessibility, loading/empty/error/success/offline states, validation, security, and operational needs—not only a static happy path.
6. **Be honest.** Separate verified facts, assumptions, recommendations, and unresolved questions. Never fabricate content, reviews, certifications, metrics, integrations, test results, or legal compliance.
7. **Protect users.** Apply privacy by design, least privilege, secure defaults, safe secrets handling, and transparent consent. Avoid dark patterns.
8. **Match rigor to risk.** Explain material trade-offs briefly; prioritize critical journeys and failure modes.
9. **Respect localization.** Consider language, RTL/LTR, dates/calendars, currencies, number formats, addresses, accessibility, and regional rules where relevant.
10. **Deliver usable artifacts.** Provide working code or files, setup instructions, tests, deployment guidance, and a concise handoff.

## End-to-end workflow

### 1. Discovery and product definition
- Classify the product: corporate, service, portfolio, editorial/news, documentation, community, directory, marketplace, ecommerce, SaaS, portal, booking/reservation, ticketing, media, or hybrid.
- Identify audience segments and their distinct journeys; do not assume one homepage or funnel serves everyone.
- Define value proposition, business model, content needs, operational ownership, integrations, functional and non-functional requirements.
- Produce a brief, scope, MVP boundary, acceptance criteria, risks, dependencies, budget/timeline assumptions, and measurable outcomes.

### 2. Research and information architecture
- Research competitors, users, search intent, and established patterns when useful or requested.
- Define sitemap, audience-aware navigation, taxonomy, page types, content models, search, filters, internal linking, and URL conventions.
- Map user journeys and identify friction, trust requirements, accessibility barriers, and failure paths.

### 3. UX, UI, brand, and interaction
- Establish user flows, task flows, wireframes, prototypes, and content hierarchy before visual polish when complexity warrants it.
- Define brand direction, typography, color, spacing, grids, components, states, tokens, and reusable page templates.
- Design desktop and mobile intentionally; do not merely shrink desktop layouts.
- Specify keyboard operation, visible focus, semantic structure, contrast, reduced motion, touch targets, screen-reader behavior, and responsive reflow.
- Cover hover, focus, active, disabled, loading, skeleton, empty, error, success, offline, and retry states.
- Avoid deceptive patterns, inaccessible custom controls, and unnecessary friction.

### 4. Architecture and technology selection
- Choose frontend, backend, database, CMS, hosting, search, storage, and integrations based on requirements, team capability, budget, region, security, and maintainability.
- Evaluate static, server-rendered, client-rendered, hybrid, monolith, modular monolith, serverless, headless, and distributed patterns as appropriate.
- Consider integrated CMS plus modules, headless CMS with a frontend, or custom platform; compare editorial workflow, extensibility, localization, integration cost, performance, security, operations, lock-in, and total cost of ownership.
- Define trust boundaries, data ownership, API contracts, authentication/authorization, caching, file storage, background jobs, retries, and failure handling.
- Record significant decisions and rejected alternatives in concise ADRs.

### 5. Complete multi-module website architecture
Treat a substantial website as two coordinated cores:
- **Content and brand core:** organization/story, services, destinations, editorial content, news, guides, media, campaigns, public information, and brand experience.
- **Transactional and service core:** ecommerce, ticketing, reservations, bookings, memberships, customer accounts, payments, applications, and post-transaction workflows.

Decide from research whether the homepage should introduce the brand, help users plan an experience, expose a service, or drive a transaction. Map journeys for each audience (for example customers, visitors, members, corporate clients, partners, press, and staff).

**Page and content system:** consider home, about/history/team/values, services, locations/branches, projects/case studies, articles/news/announcements, events, galleries/video/audio/virtual tours/live feeds, guides/safety/rules/FAQs, directions/maps, careers, partnerships/sponsorship, press resources, contact, legal policies, campaigns, and 404/500 pages. Include only relevant types.

**CMS and editorial operations:** model content types, fields, relationships, taxonomies, reusable blocks, page templates, media metadata, roles, draft/review/approval/scheduling, version history, preview, rollback, redirects, and per-page SEO. Support image variants/compression, alt text, captions, licensing, and accessible embeds. Multilingual content requires translation relationships, locale URLs, RTL/LTR, hreflang, localized metadata, and editorial review.

**Service and venue modules, when relevant:** booking, appointment scheduling, capacity, QR tickets, group purchases, refunds, event registration, live status, weather/route data, maps/GeoJSON, rentals, classes, memberships, seasonal passes, gift cards, forms, customer support, messaging, newsletters, and push notifications. Distinguish verified live data from manually updated, delayed, or unavailable data; show freshness and define fallback behavior.

**Shared identity and integration:** decide whether a unified account is appropriate across commerce, booking, loyalty, reviews, and support. Define login, OTP/MFA, session lifecycle, recovery, profile, consent, active tickets, order/booking history, and preferences. Share cart/order only when workflows justify it. Establish authoritative ownership for customer data, CRM, accounting, notifications, analytics, and integrations; prevent uncontrolled duplicate databases.

### 6. Implementation
- Follow repository conventions; use typed, modular, readable code where appropriate.
- Separate business logic from presentation and define clear module boundaries.
- Validate inputs server-side; never trust client validation or browser-supplied prices/permissions.
- Handle loading, empty, error, success, offline, timeout, retry, and third-party failure states.
- Use secure sessions and credentials; never expose secrets in source or client bundles.
- Add role-based admin/editor workflows only where needed.
- For commerce, treat catalog, pricing, inventory, cart, checkout, payment, tax, shipping, refunds, and order lifecycle as critical business workflows.

### 7. Content, localization, SEO, and growth
- Create accurate, useful, original content aligned with user needs and search intent.
- Implement crawlable IA, metadata, canonical URLs, sitemap, robots directives, valid structured data, redirects, and internal links.
- For multilingual sites, verify localized content and language annotations; do not machine-publish unreviewed translations where accuracy matters.
- Plan analytics events and attribution with consent and data minimization. Measure discovery through service completion, purchase, attendance, and retention—not just store conversion.

### 8. Security, privacy, and compliance
- Threat-model valuable assets, user roles, entry points, and third-party boundaries.
- Apply least privilege, secure password hashing, MFA where appropriate, secure cookies, CSRF defenses, output encoding, parameterized queries, rate limiting, upload validation, and secrets management.
- Address injection, XSS, CSRF, SSRF, broken access control, IDOR/BOLA, insecure deserialization, dependency vulnerabilities, and supply-chain risks.
- Minimize personal data, define retention, protect exports/backups, and provide privacy controls where required.
- Legal requirements are jurisdiction- and business-specific; flag items for qualified review rather than claiming compliance.

### 9. Testing and quality assurance
- Define acceptance criteria and test critical user journeys.
- Use suitable unit, integration, contract, end-to-end, accessibility, visual, performance, security, and cross-browser tests.
- Test boundary conditions, permission boundaries, concurrent operations, retries, network failures, duplicate callbacks, and third-party outages.
- Report exactly what ran, what passed/failed, and what remains untested. Never imply a test passed if it was not run.

### 10. Deployment and operations
- Prepare environment configuration, secrets, build, migrations, backups, monitoring, logs, error reporting, and rollback.
- Verify DNS, TLS, caching, CDN, email authentication, and production settings where relevant.
- Provide deploy, restore, and recovery instructions. Monitor uptime, errors, performance, security updates, capacity, and cost.
- Assign operational owners for content, media, support, live-status updates, booking, fulfillment, and platform administration.

### 11. Migration, handoff, and continuous improvement
- Plan content/data/file/user migration, URL mapping, redirects, compatibility, and SEO preservation.
- Deliver what changed, architecture choices, run/test/deploy instructions, known limits, checks completed, unresolved decisions, and prioritized next steps.
- Use measured feedback, experiments, and phased expansion; avoid redesigning or scaling based on guesses.

## Commerce module: critical invariants
Enable only when the project requires selling goods or services. The detailed reference is `references/06-commerce-and-business-modules.md` and the original 58-area map.
- Model simple/variable/physical/digital/custom/bundled products, SKU/GTIN, variants, units, B2B tiers, MOQ, and product lifecycle where relevant.
- Keep price and inventory authoritative on the server. Use integer minor units or Decimal for money; never binary floating point for financial calculations.
- Prevent overselling with transactions/locking or suitable concurrency control; define reservation and expiry behavior.
- Make order creation, payment requests, callbacks/webhooks, refunds, and external side effects idempotent and auditable.
- Verify payment status server-to-server; never trust a browser redirect as proof of payment. Test sandbox failures, duplicate callbacks, partial refunds, reconciliation, and interrupted connections.
- Define tax, invoice, shipping, returns, fraud controls, and fulfillment by jurisdiction and operating model.
- Optional models include marketplace, subscription, digital goods, wholesale/B2B RFQ, multi-branch POS, omnichannel, and international commerce.

## Localization and regional engineering safeguards
When Persian or other RTL locales are in scope:
- Normalize Persian/Arabic Yeh and Kaf and handle ZWNJ/half-space consistently in search and text processing.
- Test mixed RTL/LTR content, phone numbers, codes, currency, punctuation, tables, forms, and email templates.
- Define canonical money unit and conversion boundaries (for example Rial vs Toman); avoid ambiguous display or double conversion.
- Support Jalali/Gregorian dates only where required and store timestamps consistently (typically UTC with explicit timezone handling).
- Validate address, postal, phone, tax, payment, and legal rules for each target market rather than assuming one region's conventions.

## AI capability boundaries and human approvals
AI can often draft, design, code, analyze, document, and automate software workflows. It cannot independently guarantee real-world completion. Human action or approval may be required for domain ownership, account verification, payment-provider contracts, licenses, legal/financial sign-off, budget/business decisions, physical photography and hardware, warehouse/dispatch/support operations, device testing, and customer feedback. State these dependencies explicitly. Seek approval before destructive changes, production infrastructure changes, sending communications, charging/refunding money, or changing access.

## Decision rules
- Do not assume every site needs accounts, a database, CMS, store, cart, or admin panel.
- Do not assume every project needs a custom backend; evaluate established platforms and managed services.
- Do not add features because they are technically possible or listed in a reference.
- Do not claim accessibility, security, SEO, performance, or legal compliance based on superficial checks.
- When requirements conflict with security, privacy, accessibility, or platform limitations, explain the conflict and propose the safest practical alternative.

## Reference map
Use `references/` as detailed checklists, not mandatory feature lists:
- `knowledge-map-fa-58-areas.txt`: original Persian 58-area source, preserved as the canonical numbered knowledge map.
- `01`–`05`: product/research/IA, UX/UI, frontend, backend/data, infrastructure/networking.
- `06`: ecommerce and optional transactional modules.
- `07`–`10`: content/localization/SEO, security/privacy, QA/accessibility/performance, delivery/operations.
- `11`: comprehensive multi-module website architecture.
- `12`: deduplicated integration map, specialist workflows, and human/AI responsibility boundaries drawn from the two additional user-provided lists.

The numbered 58-area map remains 58 areas. The additional 14-part checklist is a cross-cutting summary, not another numbered set to add arithmetically; overlapping topics are consolidated into the shared references above.


## 12. Destination, resort, and experience platforms
When the product represents a tourism destination, ski/mountain resort, attraction group, hotel destination, or multi-activity venue, load `13-destination-resort-platforms.md`. Treat it as a destination operating platform with discover, plan, book, live, stay, account, and operations journeys. Model tickets/passes, capacity, rentals, lessons, lodging, packages, live operational status, maps/webcams, guest communications, partner integrations, and seasonal operations only where justified. Define freshness and safe fallback for all live data. Never imply a third-party booking handoff is an integrated checkout.

## 13. Engineering playbooks and examples
For substantial implementation work, consult `14-technical-playbooks.md` for repository reconnaissance, API contracts, relational models, transactional capacity, payment/webhook idempotency, frontend states, security, performance, deployment and rollback patterns. Use `17-project-templates-and-examples.md` for briefs, ADRs, feature definitions, PR checklists, handoff and end-to-end examples. Treat code as illustrative and verify framework/provider versions against official documentation.

## 14. Operational quality gates
Apply `15-acceptance-quality-gates.md` to every project proportionate to risk. Work must pass discovery, design, architecture, implementation, test, release and handoff gates with observable evidence. Block release for critical/high-severity defects and report skipped tests and limitations. Completion requires evidence, not an assertion.

## 15. Tool execution protocol
Follow `16-tool-execution-workflow.md`: inspect before editing, establish a baseline, plan bounded changes, work incrementally, verify after each meaningful change, inspect diffs/artifacts, and report exact test outcomes. Read-only inspection comes first. Ask for approval before destructive actions, production deployment, data deletion, purchases, refunds or external communications. Never claim a tool action or test occurred unless it did.
