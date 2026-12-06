# Data Platform — CIS 3339 Group 1

A full-stack **MEVN** (MongoDB Atlas, Express, Vue 3, Node.js) web application built for nonprofit organizations and Community Health Workers (CHWs) to manage **clients**, **events**, **services**, and **attendance analytics** with organization-scoped multi-tenancy and role-based access control (RBAC).

This guide is designed to help you get the project running on your machine quickly. The database is hosted on **MongoDB Atlas**, so no local MongoDB installation is required.

---

## 1. Prerequisites

Before running the project, please ensure the following are installed on your machine:

| Software | Minimum Version | Check Command |
| :--- | :--- | :--- |
| **Node.js** | `22.12+` *(required by Vite 8)* | `node -v` |
| **npm** | `10+` *(bundled with Node.js)* | `npm -v` |

> **Database:** Hosted on **MongoDB Atlas** (an active internet connection is required to connect to the cluster).

---

## 2. Quick Start (TL;DR)

The included `.env` files are already configured to connect to MongoDB Atlas. Open two terminals in the project root directory: THE ENVS ARE SENT SEPERATLEY IN THE SUBMISSION IN CANVAS, REPLACE THE EXAMPLES WITH THEM ACCORDINGLY

```bash
# Terminal 1 — Backend
cd backend
npm install
npm start

# Terminal 2 — Frontend
cd frontend
npm install
npm run serve
```

Then open **`http://localhost:4173`** in your browser and log in with:
- **Editor (Full Access):** `admin` / `admin`
- **Viewer (Read-Only):** `user` / `user`

*(If the database needs to be seeded or reset with the demo accounts and sample data, run `npm run db:init` inside `backend/` before `npm start`.)*

---

## 3. Step-by-Step Setup

### Step 1: Verify Environment Configuration

This repository includes pre-configured `.env` files (along with `.env.example` templates) in both `backend/` and `frontend/`.

#### `backend/.env`
The backend validates these variables at startup and will exit with an error if any are missing or invalid:

| Variable | Required | Description / Format |
| :--- | :---: | :--- |
| `MONGO_URL` | Yes | MongoDB Atlas connection string (`mongodb+srv://...`) |
| `ORG_ID` | Yes | **Must be a valid 24-character hex MongoDB ObjectId** |
| `JWT_SECRET` | Yes | **Must be at least 32 characters long** |
| `PORT` | No | Backend HTTP port (defaults to `3000`) |
| `CORS_ORIGIN` | No | Comma-separated list of allowed frontend origins (defaults to `http://localhost:5173,http://localhost:4173`) |
| `ORG_NAME` | No | Organization name used by `db:init` |
| `SEED_VIEWER_USERNAME` | Seed | Username for the seeded viewer account (`user`) |
| `SEED_VIEWER_PASSWORD` | Seed | Password for the seeded viewer account (`user`) |
| `SEED_EDITOR_USERNAME` | Seed | Username for the seeded editor account (`admin`) |
| `SEED_EDITOR_PASSWORD` | Seed | Password for the seeded editor account (`admin`) |

#### `frontend/.env`

| Variable | Required | Example Value | Notes |
| :--- | :---: | :--- | :--- |
| `VITE_ROOT_API` | Yes | `http://localhost:3000` | Must match the backend URL and port |

---

### Step 2: Install Dependencies & Start the Backend

Open **Terminal 1** in the project root directory:

```bash
cd backend
npm install
```

*(Optional — only needed if the Atlas database is empty)* Seed the database with the organization, demo accounts, and sample records:

```bash
npm run db:init
```

> **Note:** `npm run db:init` is **idempotent** and safe to run without wiping existing data.

Start the backend server:

```bash
npm start
```

#### Verify the Backend & Atlas Connection
Open `http://localhost:3000/health` in your browser (or run `curl http://localhost:3000/health`). You should see:

```json
{ "status": "ok", "db": "connected" }
```

---

### Step 3: Install Dependencies & Start the Frontend

Open **Terminal 2** in the project root directory (keep Terminal 1 running):

```bash
cd frontend
npm install
npm run serve
```

Vite will start the development server at **`http://localhost:5173`**. Open that URL in your browser.

---

## 4. Demo Accounts & Feature Verification Walkthrough

### Demo Credentials

| Role | Username | Password | Capabilities |
| :--- | :--- | :--- | :--- |
| **Editor** | `admin` | `admin` | Full CRUD on clients, events, and services; register/deregister event attendees; view dashboard |
| **Viewer** | `user` | `user` | Read-only access to dashboard, client/event/service lists, and detail pages |

### Suggested Grading / Testing Checklist

1. **Authentication & Session Persistence**
   - Attempt to visit `http://localhost:5173/` while logged out → redirects to `/login`.
   - Log in as `user` / `user`, refresh the browser → session persists via `localStorage` + `GET /users/session`.
2. **Dashboard & Visualizations (`/`)**
   - Verify the **Event Attendance Bar Chart** (events from the past 2 months) and **Clients by ZIP Code Donut Chart** render with data from Atlas.
   - Verify the summary data tables populate correctly.
3. **Viewer Role Restrictions (`user` / `user`)**
   - Confirm you can search and view Clients (`/findclient`), Events (`/findevents`), and Services (`/findservice`).
   - Attempt to navigate directly to `/clientform`, `/eventform`, or `/serviceform` → router guard redirects back to `/`.
4. **Editor Role Capabilities (`admin` / `admin`)**
   - Log out and log back in as `admin` / `admin`.
   - **Clients:** Create a new client (`/clientform`), search for them (`/findclient`), and edit their details (`/clientdetails/:id`).
   - **Services:** Create a new service (`/serviceform`), search for it (`/findservice`), and update it.
   - **Events & Attendance:** Create an event (`/eventform`) linked to a service, then register and deregister a client on the event/client details page.
5. **Referential Integrity Protection (`409 Conflict`)**
   - Try deleting a **client** who is currently registered for an event → blocked with an error message.
   - Try deleting an **event** that has registered attendees → blocked.
   - Try deleting a **service** currently linked to an event → blocked.

---

## 5. Project Structure & Scripts Reference

```text
Cis-3339-project-Group-1-main/
├── backend/
│   ├── auth/                # JWT verification (requireAuth), role checks (requireRole), tenant scoping
│   ├── models/models.js     # Mongoose schemas: org, users, clients, events, services
│   ├── routes/              # REST endpoints: clients, events, services, org, users
│   ├── scripts/db-init.js   # Idempotent database seeder
│   └── app.js               # Express entry point & startup validation
└── frontend/
    ├── public/              # _redirects (SPA fallback) & config.js (runtime API override)
    └── src/
        ├── api/api.js       # Axios HTTP client with Bearer token headers
        ├── components/      # DataTable.vue, barChart.vue, donutZipChart.vue
        ├── router/index.js  # Vue Router definitions & auth/role navigation guards
        ├── store/           # Pinia store (loggedInUser.js)
        └── views/           # Dashboard, Login, and CRUD views for Clients, Events, Services
```

### Available npm Scripts

- **Backend (`cd backend`)**
  - `npm start` — Run Express server (`node app.js`)
  - `npm run db:init` — Seed database (`node scripts/db-init.js`)
  - `npm run lint` — Run ESLint + Prettier checks
- **Frontend (`cd frontend`)**
  - `npm run dev` — Start Vite dev server on port `5173`
  - `npm run build` — Build production bundle to `frontend/dist`
  - `npm run serve` — Preview production build on port `4173`
  - `npm run lint` — Run ESLint + Prettier checks

---

## 6. Troubleshooting

- **`MongoServerSelectionError` / Cannot connect to MongoDB Atlas**
  - Verify your machine has an active internet connection and that a campus/corporate firewall or VPN is not blocking outbound MongoDB Atlas traffic (port `27017` / DNS SRV lookups).
  - If the Atlas cluster restricts IP access, ensure your current IP address (or `0.0.0.0/0`) is allowed under **Network Access** in MongoDB Atlas.
- **Backend exits immediately mentioning `JWT_SECRET` or `ORG_ID`**
  - Check `backend/.env`: `JWT_SECRET` must be at least **32 characters**, and `ORG_ID` must be a valid **24-character hexadecimal** string.
- **Port `3000` or `5173` already in use (`EADDRINUSE`)**
  - Stop the conflicting process, or change `PORT` in `backend/.env` and update `VITE_ROOT_API` in `frontend/.env` to match.
- **CORS errors in the browser console**
  - If Vite launches on a different port (e.g., `5174`), add that exact origin to `CORS_ORIGIN` in `backend/.env` and restart the backend server.
- **Vite fails to start with a Node version error**
  - Vite 8 requires **Node.js `22.12+`**. Check `node -v` and switch versions using `nvm use 22` (or install Node 22 LTS).

---

## 7. Contributors

- **CIS 3339 — Group 1** *Enat Woldegebriel, Alex Ayala, Huy Quy, and Kaylen Harding*