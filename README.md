# ShareWork Stride demo — deployment notes

Technical assessment deployment of the supplied `ShareWork_01_stride` project: Next.js frontend, Node.js API, MongoDB.

## Structure

- `frontend/` — Next.js 15 app (App Router). Serves the UI from `public/app.js`, `public/style.css` and `public/catalog.json`. `/api/*` is proxied to the backend through a rewrite in `next.config.mjs`.
- `backend/` — single-file Node HTTP API on port `PORT` (default 4000), storing demo state in one MongoDB document.

## Environment

Backend:

| Variable | Purpose |
| --- | --- |
| `MONGODB_URI` | MongoDB connection string. Alternatively set the three variables below and the URI is built for you. |
| `MONGODB_DB` | Database name (default `sharework_<site>`) |
| `DEMO_PASSWORD` | Password seeded for the customer demo account (default `DemoOnly2026!`) |
| `ADMIN_PASSWORD` | Password seeded for the admin demo account (defaults to `DEMO_PASSWORD`) |
| `MONGODB_CLUSTER` | Atlas cluster host, e.g. `cluster0.xxxxx.mongodb.net` |
| `MONGODB_USER` | Database user name |
| `MONGODB_PASSWORD` | Database user password |
| `PORT` | Listen port (default 4000) |

Frontend (read at build time):

| Variable | Purpose |
| --- | --- |
| `BACKEND_URL` | Base URL of the API, e.g. `https://your-api.onrender.com` |

## Local run

```
# backend
cd backend && npm install && MONGODB_URI=mongodb://127.0.0.1:27017 npm start

# frontend
cd frontend && npm install && BACKEND_URL=http://localhost:4000 npm run build && npm start
```

Then open http://localhost:3000. Demo accounts: `admin@demo.example` and `customer@demo.example` (passwords are set through the environment variables above, not the ones printed in the original UI).

## Changes made to the supplied code

1. Seeded admin password separated from the customer demo password (`ADMIN_PASSWORD`), so the admin account no longer shares the password published in the materials.
2. The login form no longer prints the shared default password; it points to the credentials shared with the evaluator.
3. `/site/:id` now resolves the catalog entry from the URL path instead of always rendering the first entry (the supplied code ignored the path segment).
4. Added `GET /api/health` for host health checks and uptime checks.
5. Added `.gitignore` and these deployment notes; documented the environment variables the original README left implicit.
6. The database connection can be supplied as separate `MONGODB_CLUSTER` / `MONGODB_USER` / `MONGODB_PASSWORD` values, so the password can be kept in the host's secret store instead of a single copied URI.

## Notes

- Demo data only: no payment gateway, no real cards, simulated orders.
- MongoDB stores all demo state in a single document, so run a single backend instance (free tiers do this by default).
- Not for production use: sessions and passwords live in that shared document, and there is no password reset flow.
