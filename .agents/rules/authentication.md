# Authentication & Security Rules

Guidelines for JWT authentication, refresh token handling, offline-first POS device sessions, and route protection.

## 1. Dual-Layer Auth Strategy (Backoffice & Offline-First POS)

Redneck ERP separates **Network/Device Authentication** from **Local POS Operator Switching**:

### A. Network & Backoffice Session (RS256 JWT + Refresh Token)
* **Access Token (RS256)**: Signed with RSA private key and includes a `kid` header so both the Go API and Self-Hosted PowerSync (`GET /.well-known/jwks.json`) can verify tokens.
* **Backoffice Web Clients**: Deliver refresh tokens strictly via `HttpOnly`, `Secure`, `SameSite=Lax` (or `Strict`) cookies. Never expose browser refresh tokens in response bodies when cookie mode is used.
* **POS Mobile/Tablet Clients (Flutter)**: Provisioned once online via email/password login (`POST /api/v1/auth/login`). Store long-lived refresh tokens securely in device Secure Storage (Keychain/Keystore), backed by revocable `device_sessions` / `refresh_tokens` records in PostgreSQL so lost/stolen POS tablets can be revoked from Backoffice.

### B. Local POS Operator Session (4–6 Digit PIN)
* POS cashiers switch shifts or unlock the terminal locally using a dedicated **POS PIN** (`pin_hash`), completely independent from the Backoffice `password_hash`.
* Use **bcrypt** (`pkg/password`) for `users.password_hash` (server-side only) and **PBKDF2-HMAC-SHA256** (with per-user random salt) for `pos_staff_pins.pin_hash` so both Go and Flutter/Dart can verify PINs natively offline without FFI overhead.
* **NEVER** sync `users.password_hash` to PowerSync/SQLite. Only sync minimal staff profiles (`id`, `user_id`, `display_name`, `role_code`, `pin_hash`, `is_active`) via `pos_staff_pins`.
* **Supervisor PIN Override**: Sensitive frontline actions (voids, large manual discounts) require supervisor PIN approval (`X-Supervisor-PIN` when online, or local supervisor PIN verification + audit log when offline, re-verified by the backend during sync).

## 2. Offline Expiry & Upload Resilience
* When a POS tablet's access token expires while offline, the client MUST remain usable locally and refresh via `POST /api/v1/auth/refresh` once connectivity returns.
* Historical POS transactions created offline while a device session was valid MUST NOT be rejected solely because the operator's account was deactivated while the device was offline (prevents blocking PowerSync's upload queue). Only reject uploads if the **device session** itself has been revoked.

## 3. Route Protection Middleware
* Use `middleware.Auth(jwtManager)` to protect endpoints.
* Retrieve authenticated user metadata cleanly via `pkg/contextutil` (`contextutil.GetUserID(c)`, `contextutil.GetUserRole(c)`).
* Use `middleware.RequireRoles(...)` (with `DEVELOPER` bypass) or permission guards for administrative endpoints.
