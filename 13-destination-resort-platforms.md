# Destination, Resort & Experience Platforms

## Purpose
Use this playbook for ski resorts, mountain destinations, theme parks, nature destinations, hotels with activities, multi-attraction venues, and seasonal tourism operators. Treat the product as a destination operating platform, not a brochure site.

## Reference patterns to learn from (do not copy)
- Whistler Blackcomb: unified trip planning across lodging, lift tickets, lessons, rentals and activities; condition reports, webcams, maps and mountain operations.
- Vail rentals: service-specific reservation flow, participant measurements, equipment/package selection, pickup versus delivery, lead-time rules, fitting and cancellation constraints.
- Zermatt: destination discovery, accommodation search, transport guidance, event/experience listings, panorama maps, live conditions, webcams and companion-app continuity.
- Deer Valley: premium guest-service positioning, capacity-aware ticket sales, lessons, lodging, dining and operational mountain reports.
- Silver Mountain: multi-season and multi-attraction inventory, bundled stay-and-play packages, lodging, waterpark, tubing, lessons and rentals.

These are observed product patterns, not proof of their underlying technology or internal architecture. Verify current behavior before using it as a requirement.

## Product discovery
Identify:
- Destination operator, individual venues, third-party suppliers, guests, residents, travel trade, staff and emergency/operations teams.
- Seasonality, operating calendar, capacity constraints, blackout dates, weather dependencies, safety rules and service-level commitments.
- Revenue streams: admission/lift tickets, lodging, equipment rental, lessons, activities, transport, dining, retail, passes, memberships, events and packages.
- Inventory ownership: first-party, partner-fed, manually managed or externally booked.
- Booking ownership and source of truth for availability, price, customer, payment, cancellation and fulfillment.
- Guest journeys: inspire → plan → compare → reserve → prepare → arrive → participate → get support → return.

## Recommended information architecture
1. Discover: destination story, seasons, experiences, highlights, editorial guides.
2. Plan: getting here, transport, accessibility, weather, maps, hours, FAQs, safety.
3. Book: tickets/passes, accommodation, lessons, rentals, activities, packages, dining/events.
4. Live: lift/ride status, trail/piste status, weather, webcams, alerts, capacity and service notices.
5. Stay: lodging, village/venue services, dining, shopping, guest support.
6. Account: bookings, tickets, waivers, saved plans, preferences, notifications.
7. Operations/admin: inventory, schedules, content, alerts, orders, refunds, partner feeds, audit.

Do not expose every module in the top navigation. Prioritize by audience research, season and critical journeys.

## Functional modules
### Tickets and passes
Model product, venue/zone, valid dates, time window, age/category, quantity, capacity pool, blackout, dynamic/static pricing, discount eligibility, transferability, redemption and scan status. Define whether tickets are date-specific, open-dated, session-based or season-long.

### Reservations and capacity
Represent resource, slot, timezone, capacity, held quantity, confirmed quantity, hold expiry, cutoff, blackout and cancellation policy. Use atomic reservation/confirmation; never rely on a client-side availability check to prevent overbooking.

### Equipment rental
Collect only required participant attributes (e.g. height, weight, age, ability, shoe/boot size, equipment preference). Model equipment categories, sizes, stock by location/date, fitting, pickup/delivery, lead times, safety checks, substitutions and return. Validate sensitive measurements and do not collect unnecessary data.

### Lessons and activities
Model activity, level, age range, instructor/guide, group size, meeting point, duration, prerequisites, required ticket/equipment, waiver, language, schedule, cancellation and weather cancellation. Do not imply a lesson includes a ticket or rental unless the selected product explicitly says so.

### Lodging and packages
Model property, room/bed capacity, stay dates, occupancy, amenities, restrictions, taxes/fees, cancellation terms and provider ownership. A package must declare included components, quantities, date compatibility, allocation rules, price breakdown and partial-cancellation behavior.

### Live mountain/destination information
Separate operational entities (lift, trail, road, shuttle, attraction, facility) from status observations. Each observation needs source, status, observed_at, updated_at, validity/freshness window and fallback. Show “unknown” or “last updated” rather than silently treating stale data as current. Safety-critical alerts require an accountable operator and escalation path.

### Maps and webcams
Define map layers, geospatial source, coordinate reference system, accessible list alternatives, mobile behavior, attribution/licensing and update ownership. Webcam feeds need rights, privacy review, refresh/failure state and accessible descriptions. Do not make maps the only way to access critical information.

### Guest account and communications
Provide booking/ticket retrieval, group participants, consent, waivers, saved plans, preferences, notifications and support history only when justified. Design email/SMS/push delivery, retries, unsubscribe, delivery status and human escalation.

## Architecture and data ownership
Prefer a modular monolith or managed commerce/booking integrations until scale or team boundaries justify distributed services. Establish a source-of-truth matrix for:
- Product/content and editorial CMS
- Availability/capacity/inventory
- Pricing/tax/discounts
- Orders/payments/refunds
- Guest identity/consent
- Operational status/alerts
- Partner systems and analytics

Use adapters around external booking, POS, PMS, CRM, payment, mapping and weather providers. Never pretend an outbound link is an integrated booking. Label the handoff and preserve context where possible.

## Critical failure scenarios
Test oversold capacity, duplicate checkout, expired holds, payment success with delayed callback, payment failure after inventory hold, partial package cancellation, supplier outage, stale snow/lift status, weather closure, timezone/DST boundaries, offline ticket retrieval, scanner duplication, refund retry and notification failure.

## Acceptance criteria
A destination platform is not ready until:
- A guest can complete each in-scope critical journey on mobile and keyboard.
- Availability is authoritative and concurrency-safe.
- Every product displays inclusions, exclusions, date/time, location, eligibility and cancellation terms before purchase.
- Live information exposes freshness and a safe unknown/unavailable state.
- Staff can correct operational status with authorization and audit history.
- Payment, refund, cancellation and partner callbacks are idempotent.
- Booking confirmation and ticket retrieval are recoverable if email/push fails.
- Critical safety information remains available during third-party outages.
- Analytics distinguish discovery, booking start, completed booking, cancellation and service fulfillment.
- Real devices, accessibility, performance and failure states have been tested.

## Delivery sequence
Discovery and source-of-truth mapping → journey/IA → prototype → domain model and integration contracts → content/live data foundation → booking modules → guest account and communications → QA/security/operations → staged launch and monitoring.
