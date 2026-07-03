# A1 Vision Real Estate — Premium Real Estate Platform

A full-featured, production-ready real estate website with a public-facing site and a protected admin panel. Built with Next.js 16 (App Router), TypeScript, Prisma, and Tailwind CSS + shadcn/ui.

Branded with a **dark navy + metallic gold** colour scheme matching the A1 Vision Real Estate logo, based in **Melbourne, Victoria**.

---

## Quick Start

```bash
# 1. Install dependencies
bun install

# 2. Create the database & generate the Prisma client
bun run db:push

# 3. Seed the database with sample data
bun run prisma/seed.ts

# 4. Start the dev server
bun run dev
```

Then open **http://localhost:3000**.

### Admin Panel Access

Navigate to the **lock icon** in the navbar (top-right) or the "Staff Login" link in the footer — this opens the admin login at `#/admin`.

| Field | Value |
|---|---|
| **Email** | `admin@a1vision.com.au` |
| **Password** | `admin123` |

> The demo database also has agent login accounts (`ravi@a1vision.com.au`, `tarush@a1vision.com.au`, etc.) — all use the password `admin123`.

---

## Project Structure

```
a1-vision-real-estate/
├── prisma/
│   ├── schema.prisma          # Database schema (13 models)
│   └── seed.ts                # Seed script — run with `bun run prisma/seed.ts`
│
├── public/
│   ├── logo.png               # A1 Vision Real Estate logo (navy + gold)
│   ├── logo.svg               # Fallback SVG logo
│   └── robots.txt
│
├── src/
│   ├── app/
│   │   ├── layout.tsx         # Root layout (fonts, theme provider, metadata)
│   │   ├── page.tsx           # Single route — renders <AppShell />
│   │   ├── globals.css        # Design tokens (navy + gold colour system)
│   │   └── api/               # REST API routes (public + admin)
│   │
│   ├── components/
│   │   ├── shared/            # Navbar, Footer, AppShell, PropertyCard, etc.
│   │   ├── public/pages/      # 18 public page components
│   │   ├── admin/             # Admin panel (13 sections)
│   │   └── ui/                # shadcn/ui component library
│   │
│   ├── hooks/
│   ├── lib/
│   │   ├── auth.ts            # JWT sessions, bcrypt, RBAC, rate limiting
│   │   ├── api.ts             # adminHandler wrapper
│   │   ├── admin-rbac.ts      # Client-side role-based access control
│   │   ├── db.ts              # Prisma client singleton
│   │   ├── constants.ts       # Business info, services, FAQs, nav items
│   │   ├── format.ts          # Price/date formatting, listing badges
│   │   ├── seed.ts            # Rich seed data
│   │   ├── types.ts           # Frontend TypeScript interfaces
│   │   └── utils.ts           # cn() class merge helper
│   │
│   └── store/                 # Zustand stores (router, auth, favorites)
│
├── .env                       # DATABASE_URL (SQLite)
├── package.json
├── next.config.ts
├── tailwind.config.ts
└── tsconfig.json
```

---

## Architecture

### Single-Route SPA

The entire app runs on **one route (`/`)** using a hash-based client-side router (`src/store/router.ts`). Navigation happens via `navigate("properties")`, `navigate("property/some-slug")`, `navigate("admin")`, etc. The `AppShell` switches between public views and the admin panel based on the hash.

### Authentication & RBAC

- **JWT sessions** stored in an httpOnly cookie (`ah_session`), 7-day expiry
- **bcrypt** password hashing
- **Role-based access control** with 4 roles: `ADMIN`, `AGENT`, `PROPERTY_MANAGER`, `MARKETING`
- **Rate limiting** — 5 failed login attempts per 5 minutes (per IP+email)
- **Audit logging** — all admin actions recorded
- All `/api/admin/*` routes are protected by `adminHandler()`

### Database

**Prisma ORM with SQLite** (development). 13 models:
`User`, `Agent`, `Suburb`, `Property`, `Inspection`, `Lead`, `Customer`, `Testimonial`, `BlogPost`, `Service`, `ContactSubmission`, `AuditLog`, `SiteSettings`.

To reset with fresh sample data:
```bash
bun run db:push
bun run prisma/seed.ts
```
Or use the **"Reset demo data"** button in the admin dashboard.

---

## Features

### Public Website
Home, Properties (search/filter/sort), Property Detail (gallery, virtual tour, agent card, Book Inspection + Enquire dialogs), Services (7 categories), Suburb Guides (8 Melbourne suburbs), Agents, Gallery, Blog, Mortgage Calculator, Contact, Testimonials, Pricing, FAQ, 404.

**Public features:** property favourites (persisted), saved searches, live chat widget, book inspections, free appraisal forms, enquiry routing to listing agents.

### Admin Panel (protected)
Dashboard, Properties (CRUD), Inspections, Leads (CRM), Customers, Blog (CMS), Testimonials (moderation), Contacts, Team, Suburbs, Reports (charts + CSV), Settings, Audit Log.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | Next.js 16 (App Router) + TypeScript 5 |
| Styling | Tailwind CSS 4 + shadcn/ui (New York style) |
| Database | Prisma ORM + SQLite (dev) |
| Auth | Custom JWT + bcrypt (httpOnly cookies) |
| State | Zustand (client state + persisted favorites) |
| Icons | lucide-react |
| Charts | recharts (admin reports) |
| Fonts | Playfair Display (serif headings) + Geist (sans body) |

---

## Design System

| Token | Value | Usage |
|---|---|---|
| **Primary** | Deep navy `#0A1A2A` | Buttons, nav, sidebar, text |
| **Gold** | Metallic gold `#D4AF37` | Accents, CTAs, dividers |
| **Background** | Crisp white | Page background |

Headings use Playfair Display (serif); body uses Geist Sans. Full light/dark mode support via `next-themes`.

---

## Scripts

| Command | Description |
|---|---|
| `bun run dev` | Start dev server (port 3000) |
| `bun run lint` | Run ESLint |
| `bun run db:push` | Push schema to database |
| `bun run prisma/seed.ts` | Seed database with sample data |
| `bun run build` | Production build |

---

## Offices

| Office | Address |
|---|---|
| **Hoppers Crossing (Head Office)** | Top Floor, 2/18 Elm Park Drive, Hoppers Crossing VIC 3029 |
| **Truganina** | Top Floor, 54 Efficient Drive, Truganina VIC 3029 |

---

© A1 Vision Real Estate. All rights reserved.
