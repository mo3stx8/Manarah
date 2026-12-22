
# Manarah Port — Smart Maritime Operations & Cargo Management


> An enterprise-grade, role-based port operations and logistics management platform for Manarah Port Authority.

Manarah Port unifies vessel traffic, berthing, cargo manifests, discharge requests, and wharf storage into a single operations hub. It pairs a **Laravel REST API** with a **React + Vite + TypeScript** client, delivering real-time updates, full **English / Arabic (RTL)** localization, and dedicated dashboards for every port role.

---

## ✨ Highlights

- **Five role-specific portals** — Shipping Agent, Port Officer, Wharf Manager, Trader, and Executive.
- **Real-time operations** via Laravel Reverb WebSockets (arrivals, status changes, notifications).
- **Dual-language UI** — English (LTR) and Arabic (RTL) with mirrored layouts.
- **RBAC security** powered by Spatie Laravel Permission + Laravel Sanctum bearer tokens.
- **Digital signature capture** for authenticating approvals and clearances.
- **Responsive design** with a light/dark themed maritime design system.

---

## 🧱 Technology Stack

| Layer | Technology |
| :--- | :--- |
| **Frontend** | React 18 · Vite · TypeScript · Tailwind CSS · Radix UI · Lucide Icons · Axios · TanStack Query · React Hook Form · Recharts |
| **Backend** | Laravel 12 · Sanctum · Spatie Permission (RBAC) · Reverb (WebSockets) · DomPDF |
| **Database** | MySQL (recommended) or SQLite |

---

## 👥 User Roles

| Role | Key Responsibilities |
| :--- | :--- |
| **Shipping Agent** | Submit anchorage requests & arrival notifications · upload cargo manifests (XML/JSON) · track clearances · monitor assigned vessels |
| **Port Officer** | Manage berthing & live vessel traffic · log operational events (pilots, tugs, drafts) · issue port clearances |
| **Wharf Manager** | Monitor cargo storage & wharf utilization · approve discharge requests · track container distribution |
| **Trader** | Request cargo discharge & container retrieval · track container location and delivery status |
| **Executive** | Authorize anchorage/arrival approvals · manage users & registrations · review operational & financial reports · trigger emergency protocols |

---

## 📋 Prerequisites

- **PHP** `>= 8.2` (with the `pdo_mysql`, `pdo_sqlite`, and `openssl` extensions)
- **Composer** `>= 2.0`
- **Node.js** `>= 18` and **npm**
- **MySQL** server (e.g. via XAMPP) **or** SQLite
- **Redis** (optional — only if you switch queue/cache drivers)

---

## 🚀 Getting Started

### 1. Backend

```bash
cd backend
cp .env.example .env        # Unix/macOS
composer install
php artisan key:generate
```

Configure your database in `backend/.env`:

```env
# MySQL (recommended — create the database first)
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=Manarah_DB
DB_USERNAME=root
DB_PASSWORD=
```

> **Note (XAMPP users):** the same credentials above work with XAMPP's bundled MySQL (`127.0.0.1:3306`, root with an empty password by default).

Then run migrations and seed default roles, permissions, test data, and users:

```bash
php artisan migrate --seed
```

Start the API and background workers:

```bash
composer run dev
```

In a **second terminal**, start the WebSocket server for real-time notifications:

```bash
php artisan reverb:start
```

### 2. Frontend

In a separate terminal, from the project root:

```bash
npm install
npm run dev
```

Open the local URL shown by Vite (default `http://localhost:3000`). The backend listens on `http://localhost:8000`. CORS is configured to allow any `localhost` / `127.0.0.1` origin and port during local development.

---

## 🔑 Default Seeded Accounts

All seeded accounts share the password:

🔒 **Password:** `password`

| Role | Email Address |
| :--- | :--- |
| **Shipping Agent** | `agent@manarah.port` |
| **Port Officer** | `officer@manarah.port` |
| **Wharf Manager** | `wharf@manarah.port` |
| **Trader** | `trader@manarah.port` |
| **Executive** | `executive@manarah.port` |

---

## 🗂️ Project Structure

```
Manarah/
├── backend/                  # Laravel 12 REST API
│   ├── app/
│   │   ├── Http/Controllers/ # API controllers (auth, agent, clearance, ...)
│   │   ├── Models/           # Eloquent models (Vessel, Wharf, Container, ...)
│   │   └── Services/         # Business logic & domain services
│   ├── database/
│   │   ├── migrations/       # Schema migrations
│   │   └── seeders/          # Roles, users, and rich test data
│   ├── routes/
│   │   └── api.php           # REST endpoint definitions
│   ├── phpunit.xml           # Test config (SQLite in-memory)
│   └── .env                  # Environment configuration
└── src/                      # React + Vite + TypeScript frontend
    ├── components/           # UI components & role portals
    ├── contexts/             # App-wide React context providers
    ├── pages/  (via router)  # Route-level screens
    ├── services/             # API clients
    ├── utils/                # Helpers & i18n translations
    └── index.css             # Design system tokens
```

---

## ✅ Tests

Backend test suites run against an isolated **in-memory SQLite** database, so they never touch your development data:

```bash
cd backend
php artisan test
```

---

## 📦 Useful Commands

| Task | Command |
| :--- | :--- |
| Seed fresh data | `php artisan migrate:fresh --seed` |
| Start queue listener | `php artisan queue:listen` |
| Watch logs (Laravel) | `php artisan pail` |
| Production frontend build | `npm run build` |
| Type-check frontend | `npm run build` (TS via Vite) |

---

## 🌐 Feature & Integration Notes

- **Internationalization** — Full English (LTR) and Arabic (RTL) support. Toggle in the top navigation bar or Account Settings.
- **Real-time operations** — Laravel Reverb pushes vessel arrivals and status updates to relevant dashboards instantly.
- **Signature capture** — HTML5 canvas signature pad under Account Settings and approval screens for authentic digital signing.
- **Idle timeout** — Unattended users are automatically signed out after 5 minutes of inactivity to protect sensitive port data.

---

## 🧪 Environment Notes (Local Development)

- CORS intentionally permits **any `localhost`/`127.0.0.1` origin on any port** so the frontend can run on whichever port you prefer during development. Tighten this to explicit origins in production.
- The security-header middleware is comprehensive; in production ensure the app runs over HTTPS so `Strict-Transport-Security` is applied.

---

## 📄 License

Copyright © 2026 SiliconCove
