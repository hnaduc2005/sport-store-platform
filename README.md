<div align="center">

<img src="./docs/images/banner.jpg" alt="T3Sport — Sport Store Platform Banner" width="100%" />

# T3Sport — Sport Store Platform

**Full-stack sports e-commerce monorepo with storefront, cart & checkout, order tracking, and an admin analytics dashboard.**

[![Live Demo](https://img.shields.io/badge/Live_Demo-t3sport--store.vercel.app-f97316?style=for-the-badge&logo=vercel&logoColor=white)](https://t3sport-store.vercel.app/)
[![Next.js](https://img.shields.io/badge/Next.js_14-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)](https://nextjs.org/)
[![NestJS](https://img.shields.io/badge/NestJS_10-E0234E?style=for-the-badge&logo=nestjs&logoColor=white)](https://nestjs.com/)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL_Neon-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://neon.tech/)
[![Prisma](https://img.shields.io/badge/Prisma_ORM-2D3748?style=for-the-badge&logo=prisma&logoColor=white)](https://www.prisma.io/)

[Live Demo](https://t3sport-store.vercel.app/) · [Tech Stack](#tech-stack) · [Features](#features) · [Getting Started](#getting-started) · [Project Structure](#project-structure)

</div>

---

## Preview

<div align="center">
  <img src="./docs/images/storefront.jpg" alt="T3Sport Storefront UI Preview" width="100%" />
</div>

---

## Overview

**Sport Store Platform (`T3Sport`)** is a full-stack e-commerce web application built as a team monorepo (`frontend` + `backend`). It provides an end-to-end shopping experience for sports footwear, apparel, and equipment, paired with a dedicated admin portal for managing products, inventory, orders, promotions, and revenue reports.

When the backend API is offline, the storefront and dashboard pages also include built-in demo fallback data (`frontend/src/lib/mock-data.ts`) so the UI remains browsable for quick local previews.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | Next.js 14 (App Router), React 18, TypeScript, Tailwind CSS |
| **Backend** | NestJS 10, Express, TypeScript, Class Validator / Transformer |
| **Database & ORM** | PostgreSQL (Neon), Prisma ORM (`url` + `directUrl` pooling) |
| **File Upload & Mail** | Multer (static `/uploads` serving), Nodemailer (SMTP notifications) |
| **Monorepo Tooling** | npm / pnpm workspaces, Concurrently |

---

## Features

### Storefront (`frontend`)
- **Catalog & Filtering (`/`, `/products`, `/products/[slug]`):** Browse by sport category, brand, price range, sale status, keyword search, and sorting (`newest`, `price-asc`, `price-desc`, `best-selling`).
- **Shopping Cart & Checkout (`/cart`, `/checkout`, `/orders`):** Persistent cart state, coupon support, order placement, and customer order tracking.
- **Account & Engagement (`/login`, `/register`, `/forgot-password`, `/reset-password`, `/profile`, `/contact`):** Authentication flows, user profile, product reviews, and customer inquiries.

### Admin Portal (`/admin/*`)
- **Analytics Dashboard (`/admin/dashboard`, `/admin/reports`):** Revenue series (daily/monthly), order summary, top-selling products, pending orders, and customer feedback indicators.
- **Catalog & Operations (`/admin/products`, `/admin/categories`, `/admin/brands`, `/admin/orders`, `/admin/coupons`, `/admin/users`, `/admin/reviews`, `/admin/feedback`):** Full management views with image upload integration.

### Backend API (`backend/src/modules`)
Global prefix: `/api` across **13 modular domains**:
`auth` · `users` · `products` · `categories` · `brands` · `cart` · `orders` · `coupons` · `reviews` · `favorites` · `media` · `reports` · `contacts`

**Prisma Schema Models (`backend/prisma/schema.prisma`):**
`User` · `Category` · `Brand` · `Product` · `ProductVariant` · `Cart` · `CartItem` · `Order` · `OrderItem` · `Coupon` · `Review` · `Favorite` · `ContactFeedback`

---

## Project Structure

```text
sport-store-platform/
├── docs/
│   └── images/                  # README banner & storefront preview
├── frontend/
│   ├── public/images/products/  # Local product image assets
│   └── src/
│       ├── app/                 # Storefront pages & /admin/* routes
│       ├── components/          # Reusable UI cards, header, admin shell
│       └── lib/                 # API client (apiFetch/apiUpload), formatters, mock data
├── backend/
│   ├── prisma/
│   │   ├── schema.prisma        # PostgreSQL + directUrl Prisma schema
│   │   └── seed.ts              # Sample categories, brands, products & demo data
│   └── src/
│       ├── main.ts              # NestJS bootstrap (/api prefix, CORS, /uploads static)
│       └── modules/             # 13 REST API feature modules
├── package.json                 # Monorepo scripts (dev, build, prisma:*)
└── pnpm-workspace.yaml
```

---

## Getting Started

### Prerequisites
- **Node.js** 20+ and **npm** 9+
- **PostgreSQL** database (e.g. [Neon](https://neon.tech/) or local Docker PostgreSQL)

### 1. Install Dependencies

```bash
npm install
```

### 2. Configure Environment Variables

Create `backend/.env` from `backend/.env.example`:

```env
DATABASE_URL="postgresql://USER:PASSWORD@HOST.neon.tech/sport_store?sslmode=require"
DIRECT_DATABASE_URL="postgresql://USER:PASSWORD@HOST.neon.tech/sport_store?sslmode=require"
FRONTEND_URL="http://localhost:3000"
JWT_SECRET="change-me"
PORT=3001

# Optional SMTP email notifications
SMTP_HOST="smtp.gmail.com"
SMTP_PORT="465"
SMTP_SECURE="true"
SMTP_USER="your_gmail@gmail.com"
SMTP_PASS="your_app_password_here"
```

Create `frontend/.env.local` from `frontend/.env.local.example`:

```env
NEXT_PUBLIC_API_URL="http://localhost:3001/api"
```

### 3. Setup Database (Prisma)

```bash
npm run prisma:generate
npm run prisma:migrate
npm run prisma:seed
```

### 4. Run Locally

```bash
# Run both frontend (http://localhost:3000) and backend (http://localhost:3001/api)
npm run dev

# Or run each workspace individually
npm run dev:frontend
npm run dev:backend
```

### 5. Production Build

```bash
npm run build
```
