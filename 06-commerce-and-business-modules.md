# Ecommerce and optional business modules
Ecommerce is one module among many. Other modules may include booking, subscriptions, marketplace, digital downloads, wholesale, multi-branch inventory, memberships, and customer portals.

For commerce, cover catalog, variants, pricing, inventory, cart, checkout, payment, tax, shipping, fulfillment, refunds, returns, promotions, fraud prevention, and order support.

Checklist:
- Model order and payment state transitions explicitly.
- Never trust client-supplied prices, discounts, or inventory.
- Test payment callbacks, duplicates, partial refunds, stock races, and failure recovery.
- Add only modules required by the actual business model.
