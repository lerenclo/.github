<div align="center">

# leren.clo

### Mobile-first fashion e-commerce, built from scratch

A full-stack, mobile-first online store for women's clothing, built for the Ukrainian market —
**Nova Poshta** delivery, **WayForPay** payments, and marketplace-grade product media.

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

**leren.clo** is a custom-built online store for women's clothing, made for the Ukrainian
market — no Shopify or WooCommerce underneath. It's fully **bilingual (Ukrainian 🇺🇦 / English)**
and **mobile-first**, built for customers who arrive from Instagram &amp; TikTok and shop from
their phones: **Nova Poshta** delivery, **WayForPay** payments, and **marketplace-grade product
media**.

<div align="center">

| 🛍️ Shopping | 🚚 Delivery | 💳 Payments |
|:---:|:---:|:---:|
| Editorial, fast, SEO-tuned | Nova Poshta &amp; international | Card, Apple/Google Pay, COD |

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
- **Customer reviews** with photo uploads.
- **Promo codes** — site-wide or limited to chosen products; an influencer link
  (`?promo=CODE`) applies the code at checkout by itself.
- **Gift certificates with a balance** — a PDF certificate that can be spent in parts
  across several orders.
- **SEO built in** — SSR, `Product` / `Organization` / `WebSite` structured data, sitemap,
  OG/Twitter cards, and Core-Web-Vitals-minded image loading.

## 🚚 Operations &amp; integrations

- **Nova Poshta API** — city/warehouse lookup, waybill tracking, and an automatic
  status-sync poller (shipped → delivered / returned) so staff never poll by hand.
- **WayForPay** — hosted card payments with webhook reconciliation.
- **Email** — styled transactional emails (order placed, order shipped with a track button).
- **Telegram** — instant new-order notifications to staff.
- **Sitniks CRM** — every confirmed order is copied into the CRM automatically; the
  catalogue is mirrored there by SKU, and failed pushes are retried in the background.
- **Google Analytics + Meta Pixel** — loaded only after the visitor's **cookie consent**,
  and switched off again if the visitor changes their mind.
- **Meta Conversions API** — purchases are reported from the browser and from the server
  with a shared event id, so each sale is counted once.

## 🤖 Product assistant

- Staff drop in photos, videos, screenshots or text — or just **forward a supplier's posts to
  the shop's Telegram bot** — and the assistant groups them into ready product drafts.
- Drafts are refined **by text or voice**, then turned into a product in one click.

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
- **📊 Deduplicated ad tracking** — browser pixel and server-side events share one id, and
  customer identifiers leave the server only as SHA-256 hashes.
- **🔗 Self-healing CRM sync** — orders reference CRM product variations that are created on
  demand, with a sweeper that retries anything the CRM refused.
- **🔁 Background sync** — an in-process poller advances order state from live carrier tracking.
- **🧱 Clean monorepo** — a framework-free domain/data **core** package that the HTTP API
  consumes, keeping business logic out of the transport layer.

---

## 🏗️ Architecture

```mermaid
flowchart LR
    U["📱 Shopper"] -->|HTTPS| E["nginx + Cloudflare · TLS edge"]
    E -->|"/*"| W["Next.js 15 · App Router<br/>Storefront"]
    E -->|"/api/*"| A["Express + TypeScript<br/>REST API"]
    W -->|SSR data| A
    A --> C["@core · domain & data layer"]
    C --> DB[("PostgreSQL<br/>via Prisma")]
    A -.-> NP["Nova Poshta API"]
    A -.-> PAY["WayForPay"]
    A -.-> TG["Telegram"]
    A -.-> MAIL["Email / SMTP"]
    A -.-> CRM["Sitniks CRM"]
    A -.-> META["Meta Conversions API"]
```

<div align="center">

**Frontend** renders the storefront · **API** owns catalog, checkout &amp; integrations ·
**Core** holds framework-free business logic · **Postgres** is the single source of truth.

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
| **Integrations** | Nova Poshta, WayForPay, Nodemailer, Telegram, Sitniks CRM, Google Analytics, Meta Pixel & Conversions API |
| **Infra** | Single VPS · nginx · Cloudflare · Let's Encrypt |

---

<div align="center">

**[🌐 lerenclo.com](https://lerenclo.com)**

Designed &amp; built as a complete, production-grade commerce platform.
<br/>
<sub>© leren.clo — all rights reserved. Code is proprietary; this README is provided for reference.</sub>

</div>
