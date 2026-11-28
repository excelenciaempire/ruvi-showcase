# Ruvi: engineering decisions

## Data that can be checked

- **No invented zeros.** If a source fails, the previous data stays with the date of its last successful sync, and the screen says which connection needs attention. A zero looks credible; a dated figure is visibly stale.
- **Unknown stays unknown.** An order without a confirmed product or shipping cost is counted apart instead of borrowing an average. Estimates and real figures are never mixed silently: a real cost reported by the logistics provider always replaces an estimate.
- **Every figure explains itself.** Cards open the calculation behind them, with the orders it includes.

## Cash on delivery

A generated order is not a sale. Ruvi separates generated, confirmed, dispatched, delivered, collected and returned orders, and reports ROAS, CPA, average ticket and margin on both bases. What the carrier pays out is the order's net (price minus shipping minus product cost), so cash and results are computed from that net, not from gross revenue.

## Real time without hammering providers

- Shopify notifies new and updated orders through webhooks registered per store; each notification triggers a normal read, so the payload itself is never trusted.
- While the app is open it checks for changes every few seconds and repaints only when an order or ad spend actually changed.
- Providers that require a second factor are read with a signed, short-lived session issued from the owner's own machine; the server never stores the password or the second factor.

## Multi-business by design

Every business is isolated with PostgreSQL row-level security; the application role cannot bypass it. Country, currency, tax profile and selling model are per business, so the same code serves a prepaid Shopify store in Argentina and a cash-on-delivery store in Colombia.

## Testing

Domain calculations, connectors and the API are covered by Python tests; the interface has Node tests on a simulated DOM. Changes are verified against the live application with a browser before they are considered done.
