# AI-Genius — Secure JWT Authentication & RBAC Subsystem

A **stateless authentication and authorization backend** for the *AI-Genius* SaaS
platform, built with **Node.js + Express** and **JSON Web Tokens (JWT)**.

Because the platform's AI models are expensive to run, this module strictly
enforces authentication, token expiration, and role-based access to stop
unauthorized API abuse.

---

## Features

- 🔑 **bcrypt** password hashing (passwords are never stored in plain text)
- 🪙 **Access tokens** (short-lived, 15 min) returned in the JSON body
- 🍪 **Refresh tokens** (long-lived, 7 days) stored in an `httpOnly`, `secure`,
  `sameSite=strict` cookie
- ♻️ **Silent refresh** endpoint that issues a new access token from the cookie
- 👮 **Role-Based Access Control** (`Admin`, `Premium_User`, `Free_User`) via a
  reusable `restrictTo(...roles)` middleware factory
- 🧯 **Centralized error handling** returning clean JSON with correct
  `401` / `403` status codes
- 🚪 **Logout** endpoint that revokes the refresh token server-side

---

## Tech Stack

| Purpose            | Package         |
| ------------------ | --------------- |
| Web framework      | express         |
| JWT signing/verify | jsonwebtoken    |
| Password hashing   | bcryptjs        |
| Cookie parsing     | cookie-parser   |
| Config / secrets   | dotenv          |
| CORS               | cors            |

> **Note on bcrypt:** this project uses `bcryptjs`, the pure-JavaScript
> implementation of the **bcrypt** hashing algorithm. Its API is identical
> (`bcrypt.hash`, `bcrypt.compare`) and it installs without native build tools,
> so the project runs anywhere. To use the native `bcrypt` package instead,
> just `npm i bcrypt` and change the two `require('bcryptjs')` lines.

---

## Project Structure

```
ai-genius-auth/
├── src/
│   ├── config/
│   │   └── env.js              # Loads & validates all env vars in one place
│   ├── data/
│   │   └── database.js         # Mock in-memory DB (users + refresh-token whitelist)
│   ├── utils/
│   │   ├── AppError.js         # Operational error class
│   │   └── jwt.js              # sign/verify access & refresh tokens
│   ├── middleware/
│   │   ├── protect.js          # Verifies access token -> sets req.user   (Task 2)
│   │   ├── restrictTo.js       # RBAC middleware factory                   (Task 4)
│   │   └── errorHandler.js     # Centralized JSON error responses
│   ├── controllers/
│   │   ├── auth.controller.js  # login / refresh / logout            (Tasks 1 & 3)
│   │   └── ai.controller.js    # mock free / premium / purge handlers
│   ├── routes/
│   │   ├── auth.routes.js
│   │   └── ai.routes.js
│   ├── app.js                  # Express app (middleware + routes)
│   └── server.js               # Entry point (seeds DB, starts server)
├── postman/
│   └── AI-Genius.postman_collection.json
├── .env.example
├── .gitignore
├── package.json
└── README.md
```

---

## Getting Started

### 1. Prerequisites
- Node.js 18+ and npm

### 2. Install
```bash
npm install
```

### 3. Configure environment
```bash
cp .env.example .env
```
Then open `.env` and set strong secrets. Generate them with:
```bash
node -e "console.log(require('crypto').randomBytes(64).toString('hex'))"
```

### 4. Run
```bash
npm start        # production-style start
npm run dev      # auto-reload with nodemon (development)
```
The API starts on `http://localhost:5000` and seeds three demo accounts.

---

## Demo Accounts

| Email                  | Password      | Role          |
| ---------------------- | ------------- | ------------- |
| admin@aigenius.com     | `Admin@123`   | Admin         |
| premium@aigenius.com   | `Premium@123` | Premium_User  |
| free@aigenius.com      | `Free@123`    | Free_User     |

---

## API Reference

### Auth

| Method | Endpoint            | Auth     | Body                          | Description                                   |
| ------ | ------------------- | -------- | ----------------------------- | --------------------------------------------- |
| POST   | `/api/auth/login`   | Public   | `{ "email", "password" }`     | Returns access token + sets refresh cookie    |
| POST   | `/api/auth/refresh` | Cookie   | —                             | Issues a new access token from refresh cookie |
| POST   | `/api/auth/logout`  | Cookie   | —                             | Revokes the refresh token & clears the cookie |

### Mock AI (protected)

| Method | Endpoint                 | Allowed Roles            | Description                |
| ------ | ------------------------ | ------------------------ | -------------------------- |
| GET    | `/api/ai/free-model`     | Any logged-in user       | Free-tier completion       |
| POST   | `/api/ai/premium-model`  | `Premium_User`, `Admin`  | Premium generation         |
| DELETE | `/api/ai/purge-cache`    | `Admin` only             | Purges the inference cache |

All protected routes expect an `Authorization: Bearer <accessToken>` header.

**Error codes:** `400` bad request · `401` missing/invalid/expired token ·
`403` valid token but role not permitted · `404` unknown route.

---

## Authentication Flow

```
            ┌─────────┐   POST /login (email + password)
            │ Client  │ ───────────────────────────────────────►┐
            └─────────┘                                          │
                 ▲     accessToken (JSON)  +  refreshToken (cookie)
                 └──────────────────────────────────────────────┘
                       │
   call protected API  │  Authorization: Bearer <accessToken>
                       ▼
            ┌──────────────────┐   token valid?  ──► run restrictTo (role ok?) ──► handler
            │ protect middleware│   expired? ─────► 401 ─► client calls /refresh
            └──────────────────┘
                       │
        access token   │  POST /refresh (refresh cookie sent automatically)
        expired         ▼
            ┌──────────────────┐  whitelist + signature valid? ──► new accessToken
            │ refresh endpoint │  revoked/expired? ─────────────► 403 ─► re-login
            └──────────────────┘
```

---

## Security Decisions (why it's built this way)

- **Two separate JWT secrets** (`JWT_ACCESS_SECRET`, `JWT_REFRESH_SECRET`):
  defense in depth — leaking one secret doesn't compromise the other token type.
- **Access token in memory, refresh token in an `httpOnly` cookie:** the access
  token is short-lived and held by the client app; the refresh token can't be
  read by client-side JavaScript, which mitigates XSS token theft.
- **`sameSite=strict`:** the cookie is never attached to cross-site requests,
  mitigating CSRF.
- **`secure` flag is environment-aware:** `true` in production (HTTPS only),
  `false` in development so the cookie works over `http://localhost`.
- **Refresh-token whitelist:** issued refresh tokens are tracked server-side so
  they can be **revoked on logout** — true statelessness is impossible if you
  also want revocation, so the whitelist is the deliberate trade-off.
- **bcrypt with salt rounds = 12:** each password gets a unique salt and a cost
  factor slow enough to resist brute force.
- **Generic "Invalid email or password" message:** prevents user enumeration.
- **JWT payload contains only `id`, `email`, `role`** — never the password or
  other sensitive data.

---

## Testing with Postman / Thunder Client

1. Import `postman/AI-Genius.postman_collection.json`.
2. Run the folders top to bottom:
   1. **Auth — Login** (saves tokens to collection variables)
   2. **AI — Allowed Access** (200s)
   3. **AI — RBAC Denied** (403 / 401 — proves authorization works)
   4. **Token Lifecycle** (refresh → logout → refresh fails)

Each request has test scripts that assert the expected status codes, so you can
also use Postman's **Collection Runner** to execute the whole workflow at once.

> To watch access-token **expiry** live, set `JWT_ACCESS_EXPIRES_IN=10s` in
> `.env`, log in, wait 10s, then call a protected route (you'll get `401`) and
> use **Refresh** to get a working token again.

---

## Mapping to the Assignment Tasks

| Task | Requirement | Where |
| ---- | ----------- | ----- |
| 1 | Hashed users + login issuing access (JSON) & refresh (cookie) tokens | `data/database.js`, `controllers/auth.controller.js` |
| 2 | JWT payload (id, email, role) + `protect` middleware | `utils/jwt.js`, `middleware/protect.js` |
| 3 | `POST /api/auth/refresh` silent refresh | `controllers/auth.controller.js` |
| 4 | `restrictTo(...roles)` + 3 role-gated AI endpoints | `middleware/restrictTo.js`, `routes/ai.routes.js` |
| Constraints | bcrypt, dotenv `.env`, centralized errors, 401/403 | `config/env.js`, `middleware/errorHandler.js` |
