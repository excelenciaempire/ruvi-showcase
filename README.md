# Ruvi

**The financial system of an online store: what each order really leaves, where the cash is, and what to fix today.**

[Live app](https://riverz-balance.onrender.com) · [Feature tour](FEATURES.md) · [Engineering](ENGINEERING.md)

Ruvi (formerly riverz Balance) connects a store's sales, payment, logistics and advertising sources and turns them into one profit-and-cash view. It is built for Latin American ecommerce: prepaid stores, cash-on-delivery stores, and stores that do both, selling through Shopify, WhatsApp or its own checkout.

![Ruvi home with the demo business](assets/ruvi-home-2026-11-27.png)

*Current application, November 27, 2026; native Spanish interface. All screenshots use the demonstration business "Casa Origen": its orders, customers and balances are generated, not real.*

## What I built

| Area | Work |
| --- | --- |
| Profit | Per-order profit after product cost, shipping, payment and platform fees, taxes and advertising; margin, ROAS, CPA and break-even targets |
| Cash on delivery | "On paper" vs "real" figures: generated orders vs dispatched orders, dispatch and return rates, what the carrier still owes and the projected result |
| Cash | Bank and wallet accounts, reserves for upcoming payments, transfers and a cash forecast |
| Orders and customers | Shopify, Mercado Libre and WhatsApp orders in one list, with customers, products and repurchase history |
| Checkout and subscriptions | An optional checkout, offers and funnel, recurring subscriptions, repurchase analysis and LTV/CAC scenarios |
| Real time | Shopify webhooks, a live refresh while the app is open, and scheduled syncs for slower sources |
| Setup | A self-onboarding that adapts to each business: where it sells, when customers pay, who delivers, country and currency |

[See every screen](FEATURES.md).

## Integrations

Shopify · Mercado Libre · Meta Ads · Mercado Pago · Dropi (logistics and cash on delivery) · riverz.co (WhatsApp sales and order confirmations) · Google Sheets (legacy export)

## Engineering approach

A number nobody can verify is worse than an empty one. When a source fails, Ruvi keeps the last known data with its date instead of writing zeros; missing costs stay unknown instead of being guessed; and each figure opens the calculation behind it. [Read the technical decisions](ENGINEERING.md).

**Python · FastAPI · PostgreSQL (Supabase, row-level security) · vanilla JavaScript · MCP · Render**

**All my development work presented here was done with AI assistance.** I use programming and software engineering fundamentals to define requirements, review code, debug failures, test behavior and take responsibility for technical decisions.

Application source, credentials and real business data remain private. This repository contains the public case study and original interface captures. It claims no revenue or profitability results for any merchant.

[Juan Diego Rios](https://github.com/excelenciaempire)
