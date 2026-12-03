# Gewest Reinaertland: Regional Portal & Management Platform

**Live Production:** [reinaertland.be](https://reinaertland.be) · **Stack:** React 19, TypeScript 5.8, Express 4, Tailwind CSS 4, Turso/LibSQL · **Portfolio:** [louisloquet.be](https://louisloquet.be/?stand=fullstack)

A full-stack web application and internal operations dashboard built for **Gewest Reinaertland**, the regional Chiro youth-movement umbrella supporting 9 local Chiro groups across Stekene, Sinaai, Kemzeke, Meerdonk, Verrebroek, and De Klinge (Belgium).

The platform combines a fast public regional website with a hardened role-based management portal covering **event scheduling with two-way Google Calendar sync**, **dynamic registration forms with SEPA/Payconiq QR payment flows**, **treasury and financial reporting**, **leader directory management**, and **photo album curation**.

---

## Key Features

### Public Website
- **Landing Page & Regional Overview:** Responsive public showcase of upcoming regional activities, affiliated Chiro groups, recent photo albums, and a rate-limited contact form.
- **Live Regional Agenda (`/agenda`):** Upcoming events automatically filtered by date, with one-click export to **Google Calendar** and **RFC 5545 `.ics` files** (Apple Calendar / Outlook).
- **Dynamic Registration Forms (`/inschrijvingen`):** Public event sign-up forms with real-time validation, optional duplicate-submission prevention, automated HTML confirmation emails, and instant **EPC/SEPA payment QR codes** for paid activities.
- **Photo Gallery (`/fotos`):** Filterable timeline of regional photo albums organized by year and category, linking out to external album hosts (Google Photos, Flickr, Dropbox).

### Protected Management Dashboard (`/beheer/*`)
- **Executive Dashboard:** Live summary of upcoming meetings, regional leadership directory, and current-year (`werkjaar`) treasury status.
- **Treasury & Financial Management (`/beheer/financien`):**
  - Bank balance tracking and per-event income/expense ledgers grouped by Chiro working year (`1 Oct to 30 Sep`).
  - Automatic revenue import from paid registration forms (separating members, leaders, and beverage contributions).
  - Print-ready annual and per-event financial reports plus high-resolution PNG exports (`html2canvas-pro`).
- **Dynamic Form Builder & Registration Manager (`/beheer/formulieren`):**
  - Custom form builder with reusable Chiro activity templates (such as *IKAA*, *Gewestweekend*, and *Cocktailquiz*).
  - Payment tracking per participant, one-click bulk payment reminder emails for unpaid registrations, CSV export (with formula-injection protection), and formatted vector PDF / printable attendance sheets (`jsPDF` + `jspdf-autotable`).
- **Two-Way Google Calendar Sync (`/beheer/agenda`):**
  - Service-account OAuth2 JWT integration synchronizing events bi-directionally between the website database and Google Calendar with smart duplicate matching.
- **Unified Leadership & Role Management (`/beheer/leiding`):**
  - Multi-role RBAC (`admin`, `groepsleiding`, `website`, `penningmeester`, `media`, `som`, `veegee`, `twizzit`, `leiding`).
  - Bulk CSV import/export with cryptographically generated one-time temporary passwords and forced first-login password reset.
  - Exclusive single-Admin ownership with a dedicated Admin transfer workflow.
- **Photo Album Manager (`/beheer/albums`):**
  - Manage external album links and cover images with **automatic client-side HTML5 Canvas WebP compression** (resizing and compressing uploaded photos in-browser to `< 60 KB` WebP to minimize server bandwidth).
- **Contact Inbox & Personal Preferences (`/beheer/berichten`, `/beheer/profile`):**
  - Message management, profile editing, password rotation, persistent dark-mode preference synced to the database, and automatic 2-hour inactivity logout.

---

## Architecture

![System Architecture](./docs/architecture.svg)

In development, Express attaches Vite in middleware mode for instant HMR on a single port. In production, Express serves the pre-built Vite bundle from `dist/` with tuned `Cache-Control` headers (`immutable` for hashed assets, `no-store` for API endpoints) alongside the `/api/*` REST backend.

---

## Security Architecture

This application was audited and hardened end-to-end against OWASP Top 10 risks:

- **Authentication & Instant Session Revocation:** Signed `HS256` JWTs stored in `HttpOnly`, `Secure`, `SameSite=Strict` cookies with sliding inactivity expiration and database-backed `tokenVersion` checks. Logging out, changing passwords, updating roles, or disabling an account immediately invalidates existing sessions server-side.
- **Strict Role-Based Access Control (RBAC):** Fresh roles are loaded from the database on every request. Forced first-login password resets (`mustChangePassword`) are enforced server-side, and sensitive operations (such as assigning or transferring the `admin` role) are strictly isolated to the active Admin.
- **Timing-Attack & Brute-Force Protection:** `bcrypt` password hashing (12 rounds) with constant-time dummy hash verification on unknown emails, plus tiered `express-rate-limit` rules on login, password changes, public forms, bulk emails, and calendar sync.
- **XSS, Injection & CSRF Defenses:**
  - Production **Content Security Policy** (`Helmet`) with `script-src 'self'` (no `'unsafe-inline'`), HSTS preload, and `X-Powered-By` disabled.
  - Production **CSRF Origin/Referer validation** on all state-changing `/api/*` requests.
  - Parameterized SQL queries across all LibSQL statements.
  - Strict URL and image protocol validation on both backend and frontend (`safeHref`, `safeImageUrl`, `safeCssUrl`) blocking `javascript:`, `data:image/svg+xml`, and CSS injection.
  - Full HTML escaping in all outgoing transactional emails and isolated print views, plus CSV/DDE formula-injection neutralization on all CSV exports.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React 19, TypeScript 5.8, React Router 7, Tailwind CSS 4, Motion, Lucide Icons, React Helmet Async |
| **Backend** | Node.js 20+, Express 4 (`tsx`), Helmet, CORS, Express Rate Limit, Cookie Parser, Nodemailer, Validator |
| **Database** | LibSQL / Turso (`@libsql/client`) with automatic schema initialization on boot |
| **Auth & Crypto** | JSON Web Tokens (`jsonwebtoken`), `bcrypt` (v6), Node `crypto` |
| **Exports & Utilities** | `jsPDF`, `jspdf-autotable`, `html2canvas-pro`, `qrcode.react` |
| **Integrations & Infra** | Google Calendar REST API v3 (OAuth2 RS256 Service Account), Render, Cloudflare |

---

## Project Structure

```text
├── server.ts                  # Express backend, REST API, auth/RBAC, DB init, SMTP & static serving
├── googleCalendar.ts          # Two-way Google Calendar API v3 client (OAuth2 JWT service account)
├── docs/architecture.svg      # System architecture diagram
├── index.html                 # Vite HTML entry point & Open Graph metadata
├── vite.config.ts             # Vite + React + Tailwind CSS 4 build configuration
├── public/                    # Static public assets (WebP/PNG images, favicon, robots.txt, sitemap.xml)
└── src/
    ├── App.tsx                # Router, DashboardLayout, session sync, Agenda, Messages & Profile views
    ├── Albums.tsx             # Album management dashboard with client-side WebP compression
    ├── components/            # Reusable modals & widgets (AddToCalendar, PasswordReset, Reporting, etc.)
    ├── pages/                 # Standalone views (Landing, Agenda, Fotos, Inschrijvingen, Financien,
    │                          #   BeheerFormulieren, LeidingBeheer, Login)
    ├── types/                 # Shared TypeScript interfaces
    └── utils/                 # Date parsing, .ics generator, PDF/PNG exporters, form templates & safeUrl
```

---

## Setup & Replication Guide

You can replicate this entire platform locally in under 5 minutes using a local SQLite file (no cloud accounts required), and optionally connect Turso, Google Calendar, and SMTP for full production parity.

### Prerequisites

- **Node.js** v18+ (**v20 or v22 LTS** recommended) and `npm`
- **Optional (Production):** a free [Turso](https://turso.tech) account, a Google Cloud Service Account for 2-way Calendar sync, and an SMTP provider for automated emails

### Step 1: Clone & Install Dependencies

```bash
git clone https://github.com/LouisLoquet/Gewest-Reinaertland-Portal.git
cd Gewest-Reinaertland-Portal
npm install
```

### Step 2: Configure Environment Variables

Copy `.env.example` to `.env`:

```bash
cp .env.example .env
```

Generate a cryptographically strong 64-byte `JWT_SECRET`:

```bash
node -e "console.log(require('crypto').randomBytes(48).toString('hex'))"
```

For a **zero-dependency local quickstart**, set the following minimal values in `.env`:

```env
TURSO_DATABASE_URL=file:./local.db
TURSO_AUTH_TOKEN=
JWT_SECRET=<paste_generated_secret_here>
ALLOWED_ORIGIN=http://localhost:3000
PORT=3000
DEFAULT_ADMIN_NAME=Admin
DEFAULT_ADMIN_EMAIL=admin@example.com
DEFAULT_ADMIN_PASSWORD=ChangeMeNow123!
```

> **Note:** If you leave `DEFAULT_ADMIN_PASSWORD` blank on an empty database, the server generates a strong random password once and prints it to stdout at first startup.

#### Full Environment Reference

| Variable | Required | Description |
| :--- | :---: | :--- |
| `TURSO_DATABASE_URL` | Yes | LibSQL/Turso URL (`libsql://...`) or `file:./local.db` locally |
| `TURSO_AUTH_TOKEN` | Yes (remote) | Turso authentication token (leave empty when using `file:./local.db`) |
| `JWT_SECRET` | Yes (prod) | Random signing secret (minimum 32 chars; 64+ recommended) |
| `ALLOWED_ORIGIN` | Yes (prod) | Allowed CORS/CSRF origin (e.g. `https://reinaertland.be`) |
| `PORT` | No | Listening port (default: `3000`) |
| `SESSION_INACTIVITY_HOURS` | No | Sliding session inactivity timeout in hours (default: `2`) |
| `DEFAULT_ADMIN_EMAIL` | No | Email for the initial admin seeded on an empty `users` table |
| `DEFAULT_ADMIN_NAME` | No | Display name for the initial seeded admin |
| `DEFAULT_ADMIN_PASSWORD` | No | Initial admin password (auto-generated once if omitted) |
| `GOOGLE_CALENDAR_ID` | No | Target Google Calendar ID (`...@group.calendar.google.com`) |
| `GOOGLE_SERVICE_ACCOUNT_EMAIL` | No | GCP Service Account email with Calendar write access |
| `GOOGLE_SERVICE_ACCOUNT_KEY_JSON` | No | Full JSON content of the GCP Service Account private key |
| `GOOGLE_API_KEY` | No | Optional Google Calendar API key for public read fallback |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`, `SMTP_FROM` | No | SMTP settings for registration confirmations and payment reminders |

### Step 3: Start Locally & Bootstrap the Admin Account

```bash
npm run dev
```

1. Open `http://localhost:3000` to inspect the public website (`/`, `/agenda`, `/inschrijvingen`, `/fotos`).
2. On first boot against a fresh database, `server.ts` automatically creates all tables and seeds the initial admin user.
3. Navigate to `http://localhost:3000/login` and sign in with `DEFAULT_ADMIN_EMAIL` and `DEFAULT_ADMIN_PASSWORD`.
4. Complete the mandatory first-login password change dialog (`FirstLoginPasswordModal`) to unlock `/beheer/*`.

### Step 4: Verify Typecheck & Production Build

```bash
# Static TypeScript check
npm run lint

# Compile production Vite bundle into dist/
npm run build

# Run production server locally (serves dist/ + /api/*)
npm start
```

### Step 5: Optional Production Integrations

#### A. Remote Turso / LibSQL Database
```bash
turso db create gewest-portal
turso db show --url gewest-portal          # -> TURSO_DATABASE_URL
turso db tokens create gewest-portal       # -> TURSO_AUTH_TOKEN
```

#### B. Two-Way Google Calendar Sync
1. In Google Cloud Console, enable the **Google Calendar API** and create a **Service Account** with a JSON key.
2. Open Google Calendar Settings for your target calendar and share it with the Service Account email using **"Make changes to events"** permission.
3. Set `GOOGLE_CALENDAR_ID`, `GOOGLE_SERVICE_ACCOUNT_EMAIL`, and `GOOGLE_SERVICE_ACCOUNT_KEY_JSON` (full JSON string) in your environment.

#### C. Transactional Email (SMTP)
Configure `SMTP_HOST`, `SMTP_PORT` (`587` for STARTTLS), `SMTP_USER`, `SMTP_PASS`, and `SMTP_FROM`. Without SMTP configured, registration submissions still succeed cleanly and email delivery is skipped gracefully.

### Step 6: Production Deployment (Render + Cloudflare)

1. **Application Server ([Render](https://render.com) Web Service or any Node.js/Docker host):**
   - **Build Command:** `npm install && npm run build`
   - **Start Command:** `npm start`
   - Set `NODE_ENV=production`, `TURSO_DATABASE_URL`, `TURSO_AUTH_TOKEN`, `JWT_SECRET` (64+ random chars), `ALLOWED_ORIGIN=https://your-domain.tld`, and optional Google Calendar / SMTP variables.
2. **Edge & TLS ([Cloudflare](https://cloudflare.com)):**
   - Point your domain via **Proxied** DNS records.
   - Set SSL/TLS encryption mode to **Full (strict)**.
   - Optionally add Cloudflare Edge Cache Rules to cache static assets while bypassing `/api/*` and authenticated `/beheer/*` routes.

---

## Available Scripts

| Command | Description |
| :--- | :--- |
| `npm run dev` | Starts Express + Vite HMR development server on `http://localhost:3000` |
| `npm run build` | Builds the optimized production frontend bundle into `dist/` |
| `npm start` | Runs the production Express server (`NODE_ENV=production`) serving `dist/` and `/api/*` |
| `npm run lint` | Runs TypeScript static type checking (`tsc --noEmit`) |
| `npm run clean` | Removes the `dist/` build directory |

---

## Author

Built and maintained by **Louis Loquet** for **Gewest Reinaertland** (Chirojeugd Vlaanderen).  
[Portfolio (`louisloquet.be`)](https://louisloquet.be/?stand=fullstack) · [LinkedIn](https://www.linkedin.com/in/louis-loquet/) · [GitHub](https://github.com/LouisLoquet)
