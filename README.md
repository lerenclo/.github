<div align="center">

# leren.clo

### Mobile-first fashion e-commerce, built from scratch

A full-stack storefront **and** admin platform for a Ukrainian women's clothing brand —
designed for an audience that shops from Instagram &amp; TikTok, on a phone, one thumb at a time.

[![Live](https://img.shields.io/badge/live-lerenclo.com-1a1814?style=for-the-badge)](https://lerenclo.com)
&nbsp;
![Status](https://img.shields.io/badge/status-in%20production-b8385a?style=for-the-badge)
&nbsp;
![Source](https://img.shields.io/badge/source-proprietary-7c7869?style=for-the-badge)

<br/>

![Next.js](https://img.shields.io/badge/Next.js%2015-000?logo=next.js&logoColor=fff)
![React](https://img.shields.io/badge/React%2019-20232a?logo=react&logoColor=61dafb)
![TypeScript](https://img.shields.io/badge/TypeScript-3178c6?logo=typescript&logoColor=fff)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20v4-38bdf8?logo=tailwindcss&logoColor=fff)
![Express](https://img.shields.io/badge/Express-000?logo=express&logoColor=fff)
![Prisma](https://img.shields.io/badge/Prisma-2d3748?logo=prisma&logoColor=fff)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169e1?logo=postgresql&logoColor=fff)

</div>

---

> **Note** — This repository is **proprietary / closed source**. This README is a public
> overview of the product and the engineering behind it. The application is live in
> production, serving real customers and orders.

---

## ✨ What it is

**leren.clo** is a bespoke e-commerce platform — no Shopify, no WooCommerce — powering a
women's fashion brand end to end: from the customer browsing a dress on their phone to the
manager printing a Nova Poshta waybill from the admin panel.

Everything is **bilingual (Ukrainian 🇺🇦 / English)**, **mobile-first**, and tuned for the
brand's real traffic: social-media shoppers on iPhones over spotty mobile data.

<div align="center">

| 🛍️ Storefront | 🎛️ Admin | 🚚 Operations |
|:---:|:---:|:---:|
| Editorial, fast, SEO-tuned | Full catalog & order control | Delivery, payments, notifications |

</div>

---

## 🛍️ Storefront features

- **Editorial, mobile-first design** — a boutique look, not a template.
- **Bilingual (uk / en)** with locale-aware routing, `hreflang`, and localized metadata.
- **Rich product pages** — size/color variants, per-size pricing &amp; stock, size charts,
  fabric composition &amp; material tags, delivery estimates.
- **Premium media** — swipeable galleries, a zoomable lightbox with blur-up placeholders and
  neighbour pre-loading, plus **video reviews** (native uploads *or* TikTok / Instagram /
  YouTube embeds).
- **Cart, favorites &amp; checkout** with live free-shipping progress nudges.
- **Nova Poshta delivery** — branch, locker or courier, with live city/warehouse search, plus
  **international shipping** with a searchable country selector.
- **Flexible payments** — card &amp; Apple/Google Pay via WayForPay, or cash-on-delivery with
  optional prepayment.
- **Public order tracking** — a non-enumerable tokenized page with a live status stepper wired
  to real Nova Poshta tracking.
- **Customer reviews** with photo uploads, **promo codes**, and **PDF gift certificates**.
- **SEO built in** — SSR, `Product` / `Organization` / `WebSite` structured data, sitemap,
  OG/Twitter cards, and Core-Web-Vitals-minded image loading.

## 🎛️ Admin panel

A complete, phone-usable back office — the brand is run entirely from it:

- **Catalog** — products, variants, categories, media managers, size charts, materials.
- **Orders** — status pipeline, Nova Poshta TTN assignment, filters &amp; counters, customer contacts.
- **Customers, promo codes, reviews moderation, CMS policy pages, site settings.**
- **Team &amp; roles** — granular per-section permissions, plus a full **audit log**.
- **Analytics** dashboard and an in-app **diagnostics log** viewer.
- **Security** — Argon2 password hashing, **TOTP 2-factor auth**, JWT sessions, rate limiting,
  and bot-fingerprint capture on orders.

## 🚚 Operations &amp; integrations

- **Nova Poshta API** — city/warehouse lookup, waybill tracking, and an automatic
  status-sync poller (shipped → delivered / returned) so staff never poll by hand.
- **WayForPay** — hosted card payments with webhook reconciliation.
- **Email** — branded transactional emails (order placed, order shipped with a track button).
- **Telegram** — instant new-order notifications to staff.

---

## 🧩 Engineering highlights

Things I'm proud of under the hood:

- **📦 Resumable chunked uploads** — mobile browsers freeze the page when you switch apps,
  killing a normal upload. Media is sliced into chunks, appended server-side, and **pauses /
  resumes** across app-switches and dropped signal instead of failing.
- **🖼️ On-the-fly image optimization** — originals are kept untouched; lightweight WebP
  derivatives are generated with **sharp** and served responsively via `next/image`
  (multi-MB phone photos → tens of KB on screen).
- **🎬 Server-side video posters** — ffmpeg extracts a real thumbnail from every uploaded clip.
- **🧾 PDF gift certificates** — rendered headlessly with Puppeteer.
- **🔁 Background sync** — an in-process poller advances order state from live carrier tracking.
- **🧱 Clean monorepo** — a framework-free domain/data **core** package that the HTTP API
  consumes, keeping business logic out of the transport layer.

---

## 🏗️ Architecture

```mermaid
flowchart LR
    U["📱 Shopper / Manager"] -->|HTTPS| E["nginx + Cloudflare · TLS edge"]
    E -->|"/*"| W["Next.js 15 · App Router<br/>Storefront + Admin UI"]
    E -->|"/api/*"| A["Express + TypeScript<br/>REST API"]
    W -->|SSR data| A
    A --> C["@core · domain & data layer"]
    C --> DB[("PostgreSQL<br/>via Prisma")]
    A -.-> NP["Nova Poshta API"]
    A -.-> PAY["WayForPay"]
    A -.-> TG["Telegram"]
    A -.-> MAIL["Email / SMTP"]
```

<div align="center">

**Frontend** renders the storefront &amp; admin · **API** owns auth, catalog, checkout &amp;
integrations · **Core** holds framework-free business logic · **Postgres** is the single source of truth.

</div>

---

## 🛠️ Tech stack

| Layer | Technology |
|---|---|
| **Frontend** | Next.js 15 (App Router), React 19, TypeScript, Tailwind CSS v4, Zustand |
| **Backend** | Node.js, Express, TypeScript, Zod |
| **Data** | PostgreSQL, Prisma ORM |
| **Media** | sharp (WebP), ffmpeg (posters), Puppeteer (PDF) |
| **Auth &amp; security** | Argon2, TOTP 2FA (speakeasy), JWT, Helmet, rate limiting |
| **Integrations** | Nova Poshta, WayForPay, Nodemailer, Telegram |
| **Infra** | Single VPS · nginx · Cloudflare · Let's Encrypt |

---

## 📸 Screenshots

> _Add product-page, checkout, and admin screenshots here._

<div align="center">

| Storefront | Product page | Admin |
|:---:|:---:|:---:|
| _coming soon_ | _coming soon_ | _coming soon_ |

</div>

---

<div align="center">

**[🌐 lerenclo.com](https://lerenclo.com)**

Designed &amp; built as a complete, production-grade commerce platform.
<br/>
<sub>© leren.clo — all rights reserved. Code is proprietary; this README is provided for reference.</sub>

</div>
