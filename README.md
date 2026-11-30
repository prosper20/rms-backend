# AATC-RMS: Reporting and Incident Management System (Backend API)

**REST API behind AATC-RMS, a role-based portal where facility vendors at the Afreximbank African Trade Centre (AATC), Abuja submit incident and operations reports for supervisors to review.**

🖥️ **Frontend:** [prosper20/rms](https://github.com/prosper20/rms) (screenshots, [live app](https://rms-drab.vercel.app))

---

## Features

- 🔐 **Auth**: bcrypt-hashed passwords, short-lived JWT access tokens and **refresh tokens in HTTP-only cookies** (rotation, persistent login, logout), plus self-service and admin password reset
- 👥 **Role-based access**: `ADMIN`, `SUPER_USER` (supervisor) and `VENDOR`; users can be disabled without being deleted
- 🏢 **Vendors**: CRUD, soft and hard delete, and assigning users to vendors
- 📁 **Reports and files**: **presigned S3 upload URLs** (the client uploads directly to S3), file metadata in Postgres, per-vendor listing with search and pagination, and delete
- 📊 **Analytics endpoints**: daily and weekly report counts and file-type breakdown for the dashboard
- 🛡️ CORS allow-list and credential middleware

## Tech stack

Node.js · TypeScript · Express · Prisma · PostgreSQL (Neon) · AWS S3 (aws-sdk) · JSON Web Tokens · bcrypt

## Architecture

```mermaid
flowchart LR
  FE[RMS Frontend] -- REST + JWT --> R[Express routers<br/>auth · users · vendors · files · uploads]
  R --> MW[verifyJWT · CORS · credentials]
  R --> C[Controllers] --> P[Prisma] --> DB[(PostgreSQL)]
  C -- presigned URLs --> S3[(AWS S3)]
  FE -- direct upload --> S3
```

### Data model

`User` (role, vendor, refresh token, active flag) → belongs to `Vendor` → has many `File` (name, type, size, S3 url/path, sharedBy, sharedAt).

## API overview

| Area | Endpoints |
| --- | --- |
| Auth | `POST /auth/user` · `POST /auth/login` · `GET /auth/refresh` · `GET /auth/login/persist` · `POST /auth/logout` · `POST /auth/reset` · `POST /auth/admin/reset-password` |
| Users | `GET /users` · `PUT /users/:userId` · `PATCH /users/:userId/disable` |
| Vendors | `POST/GET /vendors` · `GET /vendors/:vendorId` · `GET /vendors/name/:name` · `PUT /vendors/:vendorId` · `DELETE /vendors/:vendorId` (soft) · `DELETE /vendors/hard/:vendorId` · `POST /vendors/add-user` |
| Files | `POST/GET /files` · `GET/DELETE /files/:fileId` |
| Uploads | `POST /uploads/get-url` · `POST /uploads/delete` |
| Reports | `GET /reports/daily` · `GET /reports/weekly` · `GET /reports/file-type-graph` |

## Run locally

```bash
git clone https://github.com/prosper20/rms-backend.git
cd rms-backend
npm install
```

Create `.env`:

```env
PORT=4000
DATABASE_URL=postgresql://user:pass@localhost:5432/rms
AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
AWS_BUCKET_NAME=
AWS_REGION=
ACCESS_TOKEN_SECRET=
REFRESH_TOKEN_SECRET=
```

```bash
npm run dev     # pushes the Prisma schema, then starts nodemon on :4000
npm run build && npm start
```

Use `npx prisma studio` to inspect the database.

## My role

I designed and built this API and the [frontend](https://github.com/prosper20/rms) (about 17 of 19 commits) for AATC.
