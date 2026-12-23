# PizzaHub

**A pizza ordering and delivery platform.** Customers find local pizzerias and order. Vendors run their menu and accept orders. Admins keep the platform clean.

| | |
|---|---|
| Live site | https://pizzahub-client-alpha-hazel.vercel.app |
| Live API | https://pizzahub-server-orpin.vercel.app |
| Server repository | https://github.com/TanimSec/pizzahub-server |

![PizzaHub home page](docs/screenshots/home.webp)

**Contents:** [How it works](#how-it-works) · [Features](#features) · [Screens](#screens) · [Architecture](#architecture) · [Sign-in and access](#sign-in-and-access) · [Payments](#payments) · [Tech stack](#tech-stack) · [Run it locally](#run-it-locally) · [Project structure](#project-structure)

## How it works

```mermaid
flowchart LR
  V[Vendor adds a pizza] --> A{Admin review}
  A -- approved --> M[Public menu]
  A -- rejected --> V
  M --> O[Customer orders]
  O --> P[pending]
  P -- vendor accepts --> AC[accepted]
  P -- vendor rejects --> RJ[rejected]
  P -- customer cancels --> CN[cancelled]
```

Only approved items from vendors who are not blocked reach the public menu.

## Features

| Role | What they can do |
|---|---|
| **Visitor** | Browse the menu with search, category, location, price range, sorting and pagination |
| **Customer** | Order with delivery date, address and instructions; follow a status timeline; cancel pending orders; save favorites |
| **Vendor** | Add, edit, hide and delete items with images; accept or reject orders; upgrade from Free to Premium |
| **Admin** | Search, block and unblock users; approve or reject menu items; read all subscription transactions |

Everyone also gets light and dark mode, reduced-motion support, loading and empty states, toasts, and custom 404 and error pages.

## Screens

| Browse the menu | Vendor dashboard |
|---|---|
| ![Menu with search and filters](docs/screenshots/menu.webp) | ![Vendor overview with statistics and charts](docs/screenshots/vendor-dashboard.webp) |

![Vendor item list with approval status](docs/screenshots/vendor-items.webp)

## Architecture

```mermaid
flowchart LR
  B[Browser] --> N[Next.js app<br/>pages and Better Auth]
  B -- Bearer token --> E[Express API]
  N <--> D[(MongoDB)]
  E <--> D
  E -. reads public keys .-> N
  E --> I[ImgBB or Cloudinary<br/>images]
  E --> S[Stripe Checkout]
  S -- signed webhook --> E
```

- **Next.js** renders the pages and owns sign-in.
- **Express** owns the business rules. Every protected endpoint checks the role again, so hiding a button is never the only protection.
- **MongoDB** is shared by both.

### Menu filters live in the URL

Results can be shared and survive a reload. The page calls `GET /api/menu` with:

| Query | Meaning |
|---|---|
| `q` | Text in the name, description, location or category (debounced by 350 ms) |
| `category`, `location` | One of six categories; area or city |
| `minPrice`, `maxPrice` | Inclusive price range |
| `sort` | `price_asc`, `price_desc` or `newest` |
| `page`, `limit` | Pagination, 12 per page |

## Sign-in and access

```mermaid
sequenceDiagram
  participant B as Browser
  participant N as Next.js + Better Auth
  participant E as Express API
  B->>N: Sign in (email or Google)
  N-->>B: Session cookie
  B->>N: Ask for a token
  N-->>B: JWT, valid 15 minutes
  B->>E: Request with Bearer token
  E->>N: Read public keys (JWKS)
  E->>E: Check signature, issuer, audience, expiry
  E->>E: Load user, check block status and role
  E-->>B: Data, or 401 / 403
```

- The token stays in memory. It is renewed one minute before expiry, and a 401 triggers one refresh and retry.
- `proxy.ts` sends signed-out visitors to `/sign-in`. Server layouts then check the real session and role, so a customer who opens `/dashboard/admin` lands on their own dashboard.
- People choose Vendor or Customer at sign-up. Admin accounts come only from the seed script.

## Payments

Vendors pay for **Premium** through Stripe Checkout. Premium turns on only after the API receives Stripe's signed webhook. The success page just waits for that recorded status. Customer orders do not use Stripe.

To test, use Stripe test mode with card `4242 4242 4242 4242`, any future expiry and any CVC.

## Tech stack

| Area | Tools |
|---|---|
| App | Next.js, React, TypeScript |
| Interface | Tailwind CSS, shadcn/ui on Base UI, Motion, Recharts, Lucide |
| Data and forms | TanStack Query, React Hook Form, Zod |
| Auth and database | Better Auth, MongoDB |

## Run it locally

Start the [API server](https://github.com/TanimSec/pizzahub-server) first, then:

```bash
git clone https://github.com/TanimSec/pizzahub-client.git
cd pizzahub-client
npm install
cp .env.example .env.local   # fill in the values
npm run dev                  # http://localhost:3000
```

| Command | What it does |
|---|---|
| `npm run build` | Production build |
| `npm run seed` | Creates the admin account and demo data |
| `node --env-file=.env.local --import tsx scripts/seed.ts --admin-only` | Creates only the admin |

<details>
<summary><b>Environment variables</b></summary>

| Name | Purpose |
|---|---|
| `BETTER_AUTH_SECRET` | Signs sessions |
| `BETTER_AUTH_URL` | Public URL of this app, also the token issuer and audience |
| `NEXT_PUBLIC_APP_URL` | Public URL used by the auth client |
| `MONGODB_URI`, `MONGODB_DB` | Database shared with the API |
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` | Google sign-in |
| `NEXT_PUBLIC_API_URL` | Base URL of the Express API |
| `NEXT_PUBLIC_PREMIUM_PRICE_LABEL` | Premium price shown in the interface |
| `ADMIN_EMAIL`, `ADMIN_PASSWORD` | Used only by the seed script |

Only `.env.example` is committed.
</details>

**Demo accounts** made by the full seed use the password `Pizza123`: `giuseppe@pizzahub.demo` (Premium vendor), `sofia@pizzahub.demo` and `marco@pizzahub.demo` (vendors), `customer@pizzahub.demo`.

## Project structure

```text
src/
  app/
    (site)/       home, menu, item details, payment result
    (auth)/       sign-in and sign-up
    dashboard/    admin, vendor and customer areas
    api/auth/     Better Auth routes
  components/     menu, orders, dashboard, charts, layout, ui
scripts/          seed data
```

## Contact

Made by **Tasnim Rahman Tanim** · [GitHub](https://github.com/TanimSec) · [LinkedIn](https://www.linkedin.com/in/contacttasnimrahmantanim)
