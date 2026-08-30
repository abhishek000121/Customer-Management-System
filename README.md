# CustomerHub — Mini Customer Management System

A full-stack customer management app: login, dashboard, and full customer CRUD with search/filter, backed by a real SQLite database.

## Tech stack
- **Backend:** Node.js, Express, sql.js (SQLite compiled to WebAssembly — real SQLite, zero native compilation needed, works out of the box on Windows/Mac/Linux), JWT auth, bcrypt password hashing
- **Frontend:** Plain HTML, CSS, JavaScript (no build step needed)

> Note: this originally used `better-sqlite3`, which needs a C++ build toolchain (Visual Studio Build Tools on Windows) to install. It's been swapped for `sql.js` so `npm install` works with nothing but Node.js installed — no extra setup required.

## Project structure
```
customer-mgmt-system/
├── backend/
│   ├── server.js          # Express app entry point
│   ├── db.js               # SQLite setup + seed data
│   ├── middleware/auth.js  # JWT auth middleware
│   ├── routes/auth.js      # Login route
│   ├── routes/customers.js # Customer CRUD + stats routes
│   └── package.json
└── frontend/
    ├── index.html       # Login page
    ├── dashboard.html   # Dashboard with summary cards
    ├── customers.html   # Customer management (add/edit/delete/search/filter)
    ├── style.css
    └── app.js           # Shared auth + API helper functions
```

## Setup & run

1. Install dependencies:
   ```
   cd backend
   npm install
   ```

2. Start the server:
   ```
   npm start
   ```
   (or `node server.js`)

3. Open your browser at **http://localhost:3000**

The server serves both the API and the frontend, and a `database.sqlite` file is created automatically on first run, seeded with a demo admin and 5 sample customers.

## Demo login
- **Email:** admin@example.com
- **Password:** admin123

## Features implemented

**1. Login Page** — email/password fields with client-side and server-side validation, JWT-based session, error banners.

**2. Dashboard** — total customers, active customers, pending requests, inactive customers as summary cards, plus a "recently added" table.

**3. Customer Management** — add, edit, delete, search (name/email/phone), and filter by status (Active/Pending/Inactive), with a confirmation step before delete.

**4. Customer Details** — name, phone, email, address, status, and date added are tracked for every customer.

**5. Backend/API** — REST endpoints for auth and full customer CRUD, all customer routes protected by JWT, data persisted in SQLite.

| Method | Endpoint                  | Description                        |
|--------|----------------------------|-------------------------------------|
| POST   | /api/auth/login            | Log in, returns a JWT               |
| GET    | /api/customers              | List customers (supports `?search=` & `?status=`) |
| GET    | /api/customers/stats        | Dashboard summary counts            |
| GET    | /api/customers/:id          | Get one customer                    |
| POST   | /api/customers               | Add a customer                      |
| PUT    | /api/customers/:id          | Edit a customer                     |
| DELETE | /api/customers/:id          | Delete a customer                   |

**6. UI** — responsive layout (collapses to a mobile-friendly card list under 720px), clean sidebar navigation, toast notifications for success/error, inline field validation.

## Notes for the submission
- Passwords are hashed with bcrypt; never stored in plain text.
- Sessions use JWT tokens (8-hour expiry), stored in `localStorage` on the frontend.
- Input is validated on both the client (instant feedback) and server (source of truth).
- Login requires a password of at least 6 characters (client and server enforced).
- Table row actions (Edit/Delete) are wired up via event delegation with `data-*` attributes rather than inlining customer data into `onclick` HTML attributes — safer if a customer's name/address ever contains a quote or special character.
- All customer data rendered into the DOM (name, email, address, etc.) is HTML-escaped before insertion to prevent stored-XSS from customer records.
- If you want to reset the demo data, just delete `backend/database.sqlite*` and restart the server — it will reseed automatically.

## Verified end-to-end
This build was installed (`npm install`), run, and exercised via curl against every endpoint: login (success + wrong password + short password), stats, list with search, add (valid + invalid), edit, delete, unauthenticated access, and the static frontend routes — all behaved as expected.
