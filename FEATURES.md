# HirePulse — Features, Capabilities & Architecture Reference

**HirePulse** is an AI-powered talent intelligence and IT job notification platform. It bridges candidates searching for tech roles with administrators managing job feeds, ATS scrapers, and candidate profile verification.

---

## 📋 Table of Contents
1. [Candidate & Job Seeker Experience](#1-candidate--job-seeker-experience)
2. [Administrator & Recruiter Console](#2-administrator--recruiter-console)
3. [Automation & Webhook Pipeline (n8n Integration)](#3-automation--webhook-pipeline-n8n-integration)
4. [Enterprise Security & Backend Architecture](#4-enterprise-security--backend-architecture)
5. [UI/UX & Design System](#5-uiux--design-system)
6. [Complete API Reference](#6-complete-api-reference)
7. [Default Test Credentials](#7-default-test-credentials)

---

## 1. Candidate & Job Seeker Experience

### 🔎 Unified Job Feed & Advanced Filtering
Located in [`frontend/src/pages/DashboardPage.jsx`](file:///home/gragnite/HirePulse/frontend/src/pages/DashboardPage.jsx):
* **Real-time Keyword Search**: Searches simultaneously across Job Title, Company Name, and Technical Skill Tags.
* **Domain & Role Categorization**: Filter by Frontend, Backend, Full Stack, ML/AI, DevOps, Mobile, QA, etc.
* **Work Mode Toggle**: Instant switching between **Remote Only**, **Hybrid**, and **Onsite** opportunities.
* **Experience Tiers**: Filters calibrated for **Freshers**, **Mid-level**, **Senior**, or **Staff** engineers.
* **Compensation Bracket**: Filter between INR LPA, USD ranges, or competitive compensation.
* **Smart Sorting**:
  * **Soonest Deadline**: Prioritizes jobs expiring earliest.
  * **Highest Match Score**: Ranks jobs matching the candidate's skills.
  * **Freshness**: Latest published listings first.
  * **Company Name**: Alphabetical directory sorting.

### 🎯 Match Score & Deadline Urgency
* **AI Fit Match Bar**: Visual percentage bar (e.g., *95% Fit*) calculated based on user domain alignment and tag overlaps.
* **Deadline Intelligence**: Highlights urgent listings closing soon and automatically filters out expired listings.

### 👤 Persona-Based Onboarding Wizard
Located in [`frontend/src/pages/auth/ProfileSetupPage.jsx`](file:///home/gragnite/HirePulse/frontend/src/pages/auth/ProfileSetupPage.jsx):
* **Student Persona**: Captures university/college name, current year of study, branch/stream, and Student ID card photo upload.
* **Fresher Persona**: Captures graduation year, degree, and CV/Resume document upload.
* **Experienced Persona**: Captures total years of experience, past domain focus, and work credentials.

### 📄 Profile Management & Application Tracking
Located in [`frontend/src/pages/ProfilePage.jsx`](file:///home/gragnite/HirePulse/frontend/src/pages/ProfilePage.jsx):
* View and edit bio, contact details, and technical skill tags.
* Displays profile completeness score and document verification status.
* Tracks applied job history with timestamps and company details.

### 🏢 Watched Companies Rail
* Tracks hiring volume across top tech employers (Google, Microsoft, Stripe, Meta, Amazon, Vercel).
* Shows open position counts and primary technology focus areas.

---

## 2. Administrator & Recruiter Console

Located in [`frontend/src/pages/AdminDashboardPage.jsx`](file:///home/gragnite/HirePulse/frontend/src/pages/AdminDashboardPage.jsx):

### 🎓 Candidate KYC & Verification Audit
* **Audit Dashboard**: Lists registered candidates with real-time profile completion percentage calculations.
* **Document Verification Status**: Displays verification state (*Verified* vs *Unverified*).
* **Missing Items Tracker**: Explicitly identifies pending requirements per candidate (e.g., *Student ID card photo*, *Resume upload*, *Identity proof*).
* **Search Filter**: Search candidates across name, university, email, and phone number.

### 🛠️ Complete Job Indexer (CRUD)
* **Create Job**: Modal form to add job postings with custom tags, remote classification, salary, and source.
* **Edit Job**: Update existing listings with real-time synchronization to MongoDB.
* **Delete Job**: Deletes listings with safety confirmation prompts.
* **Admin Search & Filter**: Search listings by keyword, domain, remote policy, and experience tier.

---

## 3. Automation & Webhook Pipeline (n8n Integration)

Located in [`Backend/controllers/n8nController.js`](file:///home/gragnite/HirePulse/Backend/controllers/n8nController.js):

* **API Key-Secured Ingestion** (`POST /api/n8n/ingest`):
  * Protected via `x-api-key` header ([`apiKeyAuth.js`](file:///home/gragnite/HirePulse/Backend/middleware/apiKeyAuth.js)).
  * Ingests single or batch arrays of scraped jobs from external workflows (n8n, Python crawlers).
* **Deduplication Strategy**:
  * **Primary**: Job application URL.
  * **Fallback**: Case-insensitive fingerprint using `Title + Company`.
* **Stale Job Marking** (`POST /api/n8n/mark-stale`):
  * Marks removed or expired job listings as inactive.
* **ATS Connector Health Monitor** ([`SourceHealthSection.jsx`](file:///home/gragnite/HirePulse/frontend/src/pages/SourceHealthSection.jsx)):
  * Tracks operational health (*Healthy* / *Verify*), last sync timestamp, records count, and extraction confidence score for Greenhouse, Lever, RemoteOK, Ashby, and Career Pages.

---

## 4. Enterprise Security & Backend Architecture

Located in [`Backend/index.js`](file:///home/gragnite/HirePulse/Backend/index.js):

* **Role-Based JWT Authentication**:
  * Scoped tokens for candidates (`hp_user_token`) and administrators (`hp_admin_token`).
  * Non-expiring persistent sessions that survive page refreshes.
* **Timing-Safe Credential Verification**:
  * Utilizes `crypto.timingSafeEqual` for admin password checks to prevent timing attacks.
* **Cryptographic Password Security & Transparent Migration**:
  * Passwords hashed using `bcryptjs` with 12 salt rounds.
  * Transparent auto-migration that silently upgrades legacy SHA-256 hashes to bcrypt upon valid login.
* **NoSQL Injection Sanitizer**:
  * Express v5-compatible recursive sanitizer that strips keys beginning with `$` or containing `.`.
* **Security Headers & Rate Limiting**:
  * **Helmet**: Protection against XSS, clickjacking, and MIME-sniffing.
  * **Rate Limiting**: Strict limits on login endpoints (10 attempts / 15 min) and general API protection (200 requests / min).
  * **CORS Whitelist**: Origin validation for authorized frontend dev and production origins.

---

## 5. UI/UX & Design System

* **Dual Theme Engine**: Seamless toggle between Dark and Light themes with persistent state and CSS custom properties ([`index.css`](file:///home/gragnite/HirePulse/frontend/src/styles/index.css)).
* **Command Palette (`Cmd+K` / `Ctrl+K`)**: Keyboard-driven quick navigation across pages, themes, and dashboard filters ([`CommandPalette.jsx`](file:///home/gragnite/HirePulse/frontend/src/components/layout/CommandPalette.jsx)).
* **Responsive Layout**: Desktop sidebar navigation with automatic transition to a mobile slide-out drawer ([`Sidebar.jsx`](file:///home/gragnite/HirePulse/frontend/src/components/layout/Sidebar.jsx)).
* **Typography**: Modern typography utilizing *General Sans* for headings and *Satoshi* for body text.
* **Reusable UI Primitives**: Modular components for `Panel`, `Badge`, `Chip`, `LogoMark`, and `MatchBar` ([`ui.jsx`](file:///home/gragnite/HirePulse/frontend/src/components/ui.jsx)).

---

## 6. Complete API Reference

| Method | Endpoint | Authorization | Description |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/auth/signup` | Public | Register new candidate account |
| `POST` | `/api/auth/login` | Public | Authenticate candidate or admin (returns JWT) |
| `POST` | `/api/auth/setup-profile` | Candidate JWT | Submit onboarding wizard profile details |
| `PATCH` | `/api/auth/profile` | Candidate JWT | Update candidate profile & skills |
| `POST` | `/api/auth/migrate-passwords` | Admin JWT | Admin utility to migrate SHA-256 hashes to bcrypt |
| `GET` | `/api/jobs` | Public | Paginated & filtered job search |
| `POST` | `/api/jobs` | Admin JWT | Create a new job posting |
| `PUT` | `/api/jobs/:id` | Admin JWT | Update an existing job posting |
| `DELETE` | `/api/jobs/:id` | Admin JWT | Delete a job posting |
| `GET` | `/api/companies` | Public | List watched tech companies |
| `GET` | `/api/source-health` | Public | Retrieve ATS connector health metrics |
| `GET` | `/api/stats` | Public | Real-time platform KPI statistics |
| `GET` | `/api/admin/students` | Admin JWT | Candidate KYC status & completion breakdown |
| `POST` | `/api/n8n/ingest` | `x-api-key` | Webhook for batch job ingestion from scrapers |
| `POST` | `/api/n8n/mark-stale` | `x-api-key` | Invalidate stale/closed external listings |
| `GET` | `/api/n8n/sources` | Public | List active automated crawler sources |

---

## 7. Default Test Credentials

| Account | Email | Password | Access Route |
| :--- | :--- | :--- | :--- |
| **Candidate User** | `alex.dev@hirepulse.com` | `password123` | `#/login` → `#/dashboard` |
| **Administrator** | `admin@hirepulse.com` | `admin12345` *(or `admin123`)* | `#/admin/login` → `#/admin/students` |
