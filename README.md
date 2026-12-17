# Masarak — SaaS Delivery & Logistics Platform

**Live:** [masarakhub.com](https://masarakhub.com) · **Built by:** [Khaled Ayman](https://github.com/khaled-brr) (founder & sole developer)

Masarak is a multi-tenant SaaS for shipping companies. Each company gets its own workspace with branches, drivers, merchants, shipments, branding and a subscription. Merchants get their own portal, and end customers can track their parcels publicly. It was built first for the Egyptian market and supports full Arabic and English (RTL/LTR).

> This repository is a **product showcase**. The source code is private.

![Masarak landing page](screenshots/landing.jpg)

---

## What I built

| Surface | Stack | Purpose |
|---|---|---|
| **Backend API + workers** | NestJS · PostgreSQL · Redis · S3 | Multi-tenant core, auth, shipments, finance, integrations |
| **Operations dashboard** | Next.js · TypeScript | Daily work for shipping companies: receiving, pickups, warehouse, manifests, returns, drivers, COD settlement |
| **Merchant portal** | Next.js | Shipments, bulk import, wallet, couriers, store integrations, webhooks |
| **Platform admin console** | Next.js | Tenants, plans, subscriptions, leads |
| **Landing + public tracker** | Next.js | Marketing site and parcel tracking by AWB |
| **Mobile apps** | Flutter | Driver, merchant, shipping-staff and admin companion apps (App Store & Google Play) |

### Highlights
- **Multi-tenancy:** organisations, branches, roles and permissions, and per-tenant branding
- **AI assistant** inside the product, running on a hosted LLM, with per-account usage limits and bring-your-own-key support
- **Integrations:** WooCommerce, outgoing webhooks, a public REST API, plus WhatsApp and email notifications
- **Finance:** cash-on-delivery collection, merchant wallets, payouts, close-of-day and bank deposits
- **Real-time updates:** server-sent events and push notifications (APNs and FCM)
- **Bilingual design system:** a shared React component library, with Arabic/English i18n across web and mobile
- **Quality:** an end-to-end test suite (Playwright and API), local CI gating, Docker-based deployment, and monitoring and alerting

---

## Screens

**Operations dashboard**
![Operations dashboard](screenshots/operations-dashboard.jpg)

**Shipment detail with risk score and status history**
![Shipment detail](screenshots/shipment-detail.jpg)

**Merchant portal**
![Merchant portal](screenshots/merchant-portal.jpg)

**Public tracking (mobile)**

<img src="screenshots/tracking-mobile.jpg" width="320" alt="Public tracking page on mobile">

---

## Architecture (high level)

```
          ┌──────────── Next.js web apps ────────────┐     ┌──── Flutter apps ────┐
          │ landing · operations · merchant · admin  │     │ driver · merchant ·  │
          └──────────────────┬───────────────────────┘     │ staff · admin        │
                             │ REST + SSE                   └──────────┬───────────┘
                             ▼                                         │
                ┌─────────────────────────────┐◄──────────────────────┘
                │   NestJS API + background    │──► WhatsApp / Email / Push
                │   workers (multi-tenant)     │──► Webhooks · Store integrations
                └──────┬─────────┬─────────────┘──► Hosted LLM (AI assistant)
                       ▼         ▼
                  PostgreSQL   Redis        S3 storage
```

---

Interested in something similar for your business? Reach me on [Upwork](https://www.upwork.com/freelancers/~01cde77d7100c27f5d) or [LinkedIn](https://www.linkedin.com/in/kaledayman).
