# Offline-First Sync Rules (PostgreSQL + Self-Hosted PowerSync + Flutter POS)

Redneck ERP Phase 1 prioritizes an **Offline-First POS** powered by **PostgreSQL** (source of truth), **Self-Hosted PowerSync**, and a **Flutter** client.

For full technical architecture and data flow, see [docs/planning/pos-offline-first.md](../../docs/planning/pos-offline-first.md).

## 1. CQRS Data Flow Boundary (Read-Sync vs Write-API)

* **Read Path (Server -> Device)**: Changes committed to PostgreSQL stream via Logical Replication (WAL) through Self-Hosted PowerSync into the Flutter client's local SQLite database.
* **Write Path (Device -> Server)**: The Flutter POS client writes mutations locally to SQLite and enqueues them in PowerSync's upload queue. When online, the client sends mutations to **Go Fiber REST API endpoints** — NEVER directly to PostgreSQL.
* All business validations, financial calculations, state transitions, and ACID persistence are enforced by the Go backend.

## 2. Schema Design Rules for Synced Tables

1. **Client-Generatable UUID Primary Keys**:
   - Every synced table MUST use `UUID PRIMARY KEY` (e.g., `VARCHAR(36)` / `UUID`) so offline POS clients can generate collision-free IDs (UUID v4 or v7) before syncing.
2. **Offline-Safe Human-Readable Numbers**:
   - NEVER rely on PostgreSQL `SERIAL` / auto-increment sequences for `order_number` or receipt numbers generated offline.
   - Generate deterministic/conflict-free codes on the client (e.g., `<PREFIX>-<DEVICE_CODE>-<YYMMDD>-<LOCAL_SEQ>` or short ULID).
3. **SQLite-Compatible Data Types**:
   - Store monetary amounts as `BIGINT NOT NULL DEFAULT 0` (`money.Money.Amount()`), which maps cleanly to SQLite `INTEGER`.
   - Avoid complex PostgreSQL-only column types (`ARRAY`, custom enums requiring Postgres-only operators, or deeply nested `JSONB` queried on-device) in synced tables.
   - Keep `deleted_at TIMESTAMPTZ NULL` on synced tables so PowerSync Sync Rules (`WHERE deleted_at IS NULL`) cleanly propagate deletions to SQLite.

## 3. Idempotent Upload Endpoints

PowerSync's upload queue automatically retries failed or interrupted network requests.
* Every mutation endpoint consumed by PowerSync (`POST /api/v1/pos/orders`, `/pos/payments`, `/shifts/open`, `/shifts/close`, etc.) MUST be **idempotent** using the client-generated record `id` (or `idempotency_key`).
* If a record with the same `id` has already been processed and committed, return a deterministic success response (e.g. `200 OK` / `201 Created` with the existing resource) instead of failing the upload queue with a `409 Conflict`.

## 4. Transaction & Price Snapshots

* Catalog prices, tax rates, and promotions may change in the backoffice while a cashier is offline.
* The backend MUST **never** reject an already-paid offline POS order solely because catalog prices changed after the transaction was created on-device.
* `pos_order_items` and `pos_orders` MUST store immutable **snapshots** (`unit_price`, `modifier_price`, `discount_amount`, `tax_amount`, `total_amount`) captured at the moment of sale.

## 5. Security & Auth Integration with Self-Hosted PowerSync

* **2-Layer Auth Separation**: Keep **Device/Network Auth** (RS256 JWT + revocable `device_sessions` / `refresh_tokens`) separate from **Operator Auth** (local 4–6 digit POS PIN switching).
* **Never Sync Sensitive Credentials**: `users.password_hash` MUST NEVER be included in any PowerSync publication or sync bucket. Sync only minimal staff profiles (`id`, `name`, `role`, `pin_hash`, `is_active`) for offline PIN login and offline Supervisor PIN Override.
* **Offline Expiry & Deactivated Operator Resilience**: If a POS device's `access_token` expires while offline, the Flutter client keeps working locally and refreshes on reconnect. Upload endpoints MUST accept valid historical offline orders from a non-revoked device session even if the recording cashier was deactivated during the offline window (to avoid blocking PowerSync's upload queue).
* **JWKS Support**: `pkg/jwt` (RS256) MUST include a `kid` header and expose `GET /.well-known/jwks.json` so Self-Hosted PowerSync can verify JWT signatures.

## 6. Inventory Safety Rule (Future Phase)

* Offline POS clients MUST NEVER directly `UPDATE` stock balance columns (prevents lost-update anomalies across devices).
* Stock deductions from offline orders are derived server-side as **append-only `stock_movements`** inside atomic Go transactions.
