# Frenzy Adventures

The project is split into two independently installable and deployable applications:

- `frontend/` — React, TypeScript, and Vite website
- `backend/` — Express API, MongoDB models, and catalogue seed script

Your existing local MongoDB `.env` is now in `backend/.env`; its contents were not read or changed. It is ignored by Git.

## Local development

For a fresh local setup, copy `backend/.env.example` to `backend/.env` and set `MONGODB_URI`.

In the first terminal, start the API:

```powershell
cd backend
npm install
npm run seed
npm run dev
```

In a second terminal, start the website:

```powershell
cd frontend
npm install
npm run dev
```

The website runs at `http://localhost:5173` and proxies `/api` requests to `http://localhost:3000`. If MongoDB is unavailable, the API reports an explicit unavailable response instead of returning static fallback data.

For local development, leave `VITE_API_BASE_URL` empty in `frontend/.env`; the Vite development server then proxies API requests to the local backend. The checked-in example contains the production API URL.

## Hosting separately

- Build the API from `backend/` with `npm run build`; start it with `npm start`.
- Build the website from `frontend/` with `npm run build`.
- The website build emits route-specific HTML metadata for the main pages, published destination pages, curated SEO pages, and safari detail pages. Frontend-owned metadata in `frontend/src/staticSeoSafaris.ts` keeps static route generation independent of backend source. Dynamic package and destination details continue to come from the HTTP API. The sitemap includes generated routes; `robots.txt` is included in the frontend build.
- The frontend is configured for Vercel at `https://frenzy-frontend.vercel.app/`; set its build environment variable `VITE_API_BASE_URL=https://frenzy-backend-21wj.onrender.com`.
- The backend is configured for Render at `https://frenzy-backend-21wj.onrender.com/`; set `CORS_ORIGINS=https://frenzy-frontend.vercel.app` (add other permitted origins as a comma-separated list).
- When deploying from this existing repository, set Vercel’s Root Directory to `frontend/` and Render’s Root Directory to `backend/`. Each directory is self-contained for its own install, build, and run commands.
- Add the MongoDB connection string to `backend/.env` locally, or configure `MONGODB_URI` in the backend hosting provider. Never put MongoDB credentials in frontend environment variables.

Use `backend/.env.example` and `frontend/.env.example` as environment templates.
Each project has its own `package.json`, lockfile, TypeScript configuration, and build command. Install, build, and deploy from within its project directory; neither project imports source files from the other.

## API

- `GET /api/health`
- `GET /api/safaris` — supports `q`, `category`, `destination`, `featured`, `page`, and `limit`
- `GET /api/safaris/filters`
- `GET /api/safaris/:slug`
- `GET /api/destinations` and `GET /api/destinations/:slug`
- `POST /api/inquiries` — validates and stores a contact request; limited to five submissions per 15 minutes

Safari and destination images are represented by URL and alt-text metadata in MongoDB; image files remain hosted separately. The seed script upserts the current catalogue without deleting other records. It currently contains 24 safari records, while the live catalogue's displayed count has previously reported 26. Confirm the two missing records before launch rather than inventing package data.

There are no public admin write endpoints. Add and manage catalogue content through a future authenticated admin workflow; the seed command is provided only for bootstrapping the current static records.
