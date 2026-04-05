# Web Management System

Starter app aligned with the features in your guide: **authentication (JWT + bcrypt)**, **roles** (admin / manager / user), **dashboard** with stats, **CRUD** for employees (search + filters via query), **profile** and **password change**, and an **admin** screen to change user roles.

## Prerequisites

- Node.js 18+

## Quick start

**Terminal 1 — API**

```bash
cd backend
npm install
npm run dev
```

API runs at `http://localhost:4000`. On first run it creates a default admin if the database is empty:

- **Email:** `admin@example.com`
- **Password:** `admin123`

**Terminal 2 — UI**

```bash
cd frontend
npm install
npm run dev
```

Open `http://localhost:5173`. The dev server proxies `/api` to the backend.

## Roles

| Role    | Employees                         | Users & roles |
|---------|-----------------------------------|---------------|
| admin   | Create, edit, delete              | Full access   |
| manager | Create, edit                      | —             |
| user    | View only                         | —             |

Public **Register** creates accounts with role `user`. Promote users in **Users & roles** (admin only).

## Data storage

User and employee records are stored in `backend/data/data.json` (simple file DB for learning and demos). Set `JWT_SECRET` in the environment for anything beyond local use.

## Production build

```bash
cd frontend && npm run build
```

Serve `frontend/dist` behind your host of choice and configure it to forward `/api` to the Node server (or set `VITE_API_URL` if you add that to the client later).
