# Bazaaro – Frontend + Backend + Database

**Stack:** Node.js, Express (REST API), SQLite (Node's built-in node:sqlite), JWT auth, bcrypt password hashing.

## Run
    npm install
    npm start        # http://localhost:3000  (serves the website AND the API; auto-seeds an empty DB)
    npm test         # API smoke tests on a temporary DB

Demo logins: sarah.j@example.com / password123 (also alex.m@, hamza.k@, elena.r@example.com).

## Admin access (optional)
No admin password or invite code is stored in the code. Set them yourself:

- `ADMIN_PASSWORD`: creates `admin@bazaaro.com` with this password when an empty database is first seeded.
- `ADMIN_INVITE_CODE`: lets people register as admin with this code.

Example (PowerShell): `$env:ADMIN_PASSWORD="your-password"; npm start`
(macOS/Linux): `ADMIN_PASSWORD=your-password npm start`

Requires Node.js 22.13 or newer

## Database (data/bazaaro.db)
users, listings, listing_images, favorites, messages, offers – see server/db.js (foreign keys, cascading deletes, CHECK constraints).

## REST API (prefix /api)
| Method | Path | Auth | Purpose |
|---|---|---|---|
| POST | /auth/register, /auth/login | – | create account / get JWT |
| GET | /auth/me | yes | current user |
| PUT | /users/me | yes | edit profile |
| GET | /listings | – | list; query: search, categories, conditions, minPrice, maxPrice, city, sortBy, sellerId |
| GET | /listings/:id | – | one listing |
| POST | /listings | yes | create |
| PUT / DELETE | /listings/:id | owner/admin | update / delete |
| POST | /listings/:id/toggle-sold | owner/admin | mark sold/available |
| GET, POST | /favorites, /favorites/:id/toggle | yes | saved items |
| GET, POST | /messages | yes | messages to sellers |
| GET, POST, PATCH | /offers, /offers/:id | yes | make offer; seller accepts/declines |
| GET, DELETE | /admin/users, /admin/users/:id | admin | moderation |

Frontend JS (js/listings.js, js/auth.js) now calls this API instead of localStorage.
