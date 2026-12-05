# HirePulse 🚀

HirePulse is an AI-powered talent intelligence and job notification workspace. It brings together recruiter intelligence and candidate search into a consolidated interface, backed by a Node.js/Express/MongoDB API and React + Vite frontend.

---

## ⚡ Quick Start

### 1. Prerequisites
- **Node.js**: v18+ (tested with Node v24)
- **MongoDB**: Community server running locally on `localhost:27017`

### 2. Configure Environment Variables
Copy the `.env.example` templates to `.env`:

```bash
# Backend (.env)
cp Backend/.env.example Backend/.env

# Frontend (.env)
cp frontend/.env.example frontend/.env
```

Default credentials in `Backend/.env`:
- **Admin**: `admin@hirepulse.com` / `admin12345` (or `admin123`)
- **Demo Candidate User**: `alex.dev@hirepulse.com` / `password123`
- **JWT Secret**: Configured for local development
- **MongoDB**: `mongodb://127.0.0.1:27017/hirepulse`

### 3. Seed Database
Populate MongoDB with demo jobs, companies, candidate accounts, and scraper health statuses:

```bash
npm run seed
# or
npm --prefix Backend run seed
```

### 4. Run Both Backend & Frontend Concurrently
From the root directory:

```bash
npm run dev
```

This starts:
- 📡 **Backend API**: `http://localhost:5000`
- 💻 **Frontend Web App**: `http://localhost:5173`

---

## 📁 Project Structure

```text
HirePulse/
├── Backend/                 # Express.js REST API
│   ├── controllers/         # Auth, Jobs, Companies, Admin, Health, n8n Ingest
│   ├── middleware/          # JWT auth & API key validation
│   ├── models/              # Mongoose models (User, Job, Company, SourceHealth)
│   ├── data.js              # Mock/Initial dataset
│   ├── seed.js              # Database seed script
│   ├── index.js             # API entrypoint
│   ├── .env                 # Environment config
│   └── .env.example         # Environment template
│
├── frontend/                # React (Vite) Application
│   ├── src/
│   │   ├── components/      # UI components, layout, cards, filters
│   │   ├── context/         # AuthContext (state & tokens)
│   │   ├── pages/           # Candidate dashboard, Admin console, Auth pages
│   │   ├── utils/           # API client methods
│   │   ├── styles/          # Tailwind & custom design tokens
│   │   ├── App.jsx          # Hash routing & auth guards
│   │   └── main.jsx         # App mounting
│   ├── .env                 # Frontend API config
│   └── .env.example         # Frontend template
│
└── package.json             # Root workspace runner (concurrently)
```

---

## 🔑 Default Accounts

| Role | Email | Password | Access / Route |
| :--- | :--- | :--- | :--- |
| **Candidate** | `alex.dev@hirepulse.com` | `password123` | `http://localhost:5173/#/dashboard` |
| **Administrator** | `admin@hirepulse.com` | `admin12345` (or `admin123`) | `http://localhost:5173/#/admin/students` |

---

## 🛠️ API Reference Summary

- `GET /api/jobs` — Filterable & paginated job listings with deadline calculation.
- `POST /api/jobs` — Create listing (Admin only).
- `PUT /api/jobs/:id` — Update listing (Admin only).
- `DELETE /api/jobs/:id` — Delete listing (Admin only).
- `GET /api/companies` — Watched companies directory.
- `GET /api/source-health` — Connector status and reliability metrics.
- `GET /api/stats` — Realtime stats counter.
- `POST /api/auth/signup` — Candidate user registration.
- `POST /api/auth/login` — Candidate and Admin authentication (JWT).
- `GET /api/admin/students` — KYC and student progress reports (Admin only).
- `POST /api/n8n/ingest` — Automated scraping pipeline ingest (`x-api-key` protected).
