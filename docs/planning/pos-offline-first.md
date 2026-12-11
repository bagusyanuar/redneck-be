# Technical Planning: Phase 1 Single-Store Offline-First POS (Go + PostgreSQL + Self-Hosted PowerSync + Flutter)

> **Status:** Approved Architecture Baseline (Phase 1)  
> **Companion PRD:** [docs/PRD.md](../PRD.md) (Non-technical Global PRD in Bahasa Indonesia)  
> **Related Rules:** [.agents/rules/offline-sync.md](../../.agents/rules/offline-sync.md), [.agents/rules/multi-tenancy.md](../../.agents/rules/multi-tenancy.md)

---

## 1. Architecture Decisions Locked for Phase 1

1. **Client App**: **Flutter** POS application using PowerSync Flutter SDK (`powersync` + local SQLite) and ESC/POS thermal printer integration (Bluetooth / LAN).
2. **Sync Engine**: **Self-Hosted PowerSync Service** connected to PostgreSQL via Logical Replication (WAL).
3. **Tenancy / Store Scope**: **Single-Store (1 Store)** for Phase 1. No `organization_id`, `brand_id`, or `outlet_id` columns yet, while preserving UUID primary keys and versioned SQL migrations (`golang-migrate`) for clean future expansion.
4. **Backend Stack**: Go (`github.com/bagusyanuar/redneck-be`), Fiber v3, GORM (PostgreSQL), Viper, Uber Zap, RS256 JWT.

---

## 2. CQRS Sync Architecture (Read-Sync vs Write-API)

PowerSync handles **Read Synchronization** (PostgreSQL -> SQLite), while the Go Fiber API remains the sole **Write Gatekeeper** (Flutter upload queue -> Go REST API -> PostgreSQL).

```text
┌────────────────────────────────────┐      REST API (Idempotent Upload Queue)
│     Flutter POS Client             │ ──────────────────────────────────────────► ┌──────────────────────────┐
│  • Local SQLite (PowerSync SDK)    │                                             │  redneck-be              │
│  • Reactive UI (db.watch streams)  │                                             │  (Go + Fiber v3 + GORM)  │
│  • LAN/BT Thermal Printer (ESC/POS)│                                             └────────────┬─────────────┘
└─────────────────▲──────────────────┘                                                          │
                  │                                                                             │
                  │ Sync Stream (PowerSync Sync Rules)                                          │ ACID Write
                  │                                                                             ▼
┌─────────────────┴──────────────────┐      PostgreSQL Logical Replication (WAL)   ┌──────────────────────────┐
│  Self-Hosted PowerSync Service     │ ◄────────────────────────────────────────── │  PostgreSQL              │
│  (Auth via Go JWKS /.well-known)   │                                             │  (wal_level = logical)   │
└────────────────────────────────────┘                                             └──────────────────────────┘
```

### Why Write-API Instead of Direct Client-to-DB Writes?
- Enforces server-side business rules, RBAC permissions, shift state invariants, and audit logging.
- Supports atomic multi-table writes (`pos_orders` + `pos_order_items` + `pos_order_item_modifiers` + `pos_payments`) in a single Go transaction (`pkg/trx`).
- Prevents tampered totals or unauthorized overrides.

---

## 3. PostgreSQL & Self-Hosted PowerSync Requirements

1. **PostgreSQL WAL Configuration**:
   - Enable `wal_level = logical` on PostgreSQL.
   - Create a replication role and a dedicated publication for synced tables:
     ```sql
     CREATE PUBLICATION powersync FOR TABLE
         store_settings,
         categories,
         products,
         product_variants,
         modifiers,
         payment_methods,
         cashier_shifts,
         cash_movements,
         pos_orders,
         pos_order_items,
         pos_order_item_modifiers,
         pos_payments;
     ```
   - *(Note: Never publish `users.password_hash`! If offline PIN verification is enabled, use a dedicated minimal table/view or explicitly restrict synced columns in the publication / sync rules.)*
2. **JWKS Endpoint (`GET /.well-known/jwks.json`)**:
   - `pkg/jwt` uses **RS256** and embeds a `kid` header in issued JWTs.
   - Expose `/.well-known/jwks.json` on the Go server so the Self-Hosted PowerSync container verifies tokens without shared secrets.
3. **Sync Rules Windowing (Keep Tablet SQLite Fast)**:
   - Master data (`store_settings`, `categories`, `products`, `modifiers`, `payment_methods`) syncs globally (filtered by `WHERE deleted_at IS NULL`).
   - Transactional data (`cashier_shifts`, `pos_orders`, `pos_order_items`, `pos_payments`) syncs active/open shifts plus recent history (e.g., last 30 days) so long-running POS tablets remain lightweight.

---

## 4. Phase 1 Backend Module Roadmap

| Order | Module | Sync Mode | Core Responsibilities |
| :---: | :--- | :--- | :--- |
| 0 | **Foundation (`pkg/`, `config`, `bootstrap`)** | N/A | Shared utilities (`money`, `response`, `validator`, `jwt` + JWKS, `trx`, `gormscope`, `contextutil`, `logger`, `password`, `ptr`, `strutil`, `limiter`), health probes, Viper config, Fiber setup. |
| 1 | **`auth` & `user`** | Selective / Online Auth | Email/password login (backoffice), Fast PIN login (POS), refresh tokens, `/.well-known/jwks.json`, staff CRUD & `/users/lookup`. |
| 2 | **`store`** | Read-Only Sync | Store profile, receipt header/footer, tax & service charge config, payment method presets. |
| 3 | **`catalog`** | Read-Only Sync | Categories, products, variants, modifiers/add-ons, availability toggle (`is_available`). |
| 4 | **`shift`** | Bidirectional Sync | Open shift (`initial_cash`), petty cash in/out (`cash_movements`), close shift (`actual_cash`, variance calculation). |
| 5 | **`pos`** | Bidirectional Sync | Idempotent order submission (`POST /pos/orders`), price/tax/discount snapshots, split payments, supervisor-PIN void & audit log, sales summary reports. |

---

## 5. Offline-First Guardrails for Flutter <-> Go Integration

1. **Client-Generated UUIDs**:
   - Flutter generates UUID v4/v7 for shifts, orders, items, and payments offline.
   - Go endpoints accept client-supplied `id` and validate UUID format.
2. **Conflict-Free Offline Order Numbers**:
   - Format: e.g. `ORD-<DEVICE_CODE>-<YYMMDD>-<LOCAL_SEQ>` generated deterministically on the POS device (`UNIQUE` constraint in PostgreSQL).
3. **Idempotent `uploadData` Handlers**:
   - `PowerSyncBackendConnector.uploadData` in Flutter groups pending `CrudEntry` items into business payloads (e.g., full order payload) and sends them to idempotent Go endpoints (`POST /api/v1/pos/orders`).
   - If the `id` already exists in PostgreSQL, the Go backend returns `200 OK` / `201 Created` with the existing record so Flutter can safely mark the CRUD transaction complete.
4. **Price Snapshots**:
   - `pos_order_items` persists `unit_price`, `modifier_total`, `discount_amount`, and `subtotal` captured at transaction time on-device; Go never rejects an already-paid offline order if catalog prices changed later.
5. **Financial Precision (`BIGINT`)**:
   - All monetary columns use PostgreSQL `BIGINT` (`money.Money.Amount()`), mapping cleanly to SQLite `INTEGER` on Flutter without floating-point drift.
6. **Offline Total Printing**:
   - Kitchen tickets and customer receipts are printed directly from Flutter over local Bluetooth/LAN thermal printers, requiring zero internet connectivity.
