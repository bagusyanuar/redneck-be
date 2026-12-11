# RBAC & Lookup Endpoints Guidelines

This document governs the Role-Based Access Control (RBAC) architecture and UI Reference/Lookup endpoints across Redneck ERP.

---

## 1. The RBAC & Combobox Problem

In an FnB ERP and POS system:
- **Administrative CRUD Endpoints** (`GET /users`, `GET /products`, `GET /categories`) manage full entities with sensitive data (PII, salary, costs, margin, audit timestamps, PIN hashes). These endpoints are strictly restricted to managerial roles (`OWNER`, `MANAGER`, `ADMIN`).
- **Operational Frontend Needs**: Frontline staff (cashiers, baristas, waiters) constantly need reference data in UI dropdowns/comboboxes:
  - POS cashier selecting an assigned waiter for table service.
  - Cashier selecting active payment methods or discount presets.
  - Store manager assigning a shift to an active employee.
- **The Pitfall**: If low-privilege roles call administrative `GET /users`, they either get `403 Forbidden` (breaking the UI) or, if permissions are loosened, the system leaks sensitive employee data.

**The Solution**: Strict architectural decoupling between **Administrative Management Endpoints** and **Lightweight Lookup Endpoints**.

---

## 2. Role Structure (Phase 1: Single-Store)

In Phase 1 (Single-Store), roles separate management capabilities from frontline POS operations:

| Role | Access Level | Typical Responsibilities |
| :--- | :--- | :--- |
| **`DEVELOPER`** | System / Bypass | Platform maintenance and full technical access (hidden from UI lookup). |
| **`OWNER` / `ADMIN`** | Store Management | Full store settings, menu/price management, staff & role management, financial reports. |
| **`MANAGER` / `SUPERVISOR`** | Operational Management | Daily store operations, shift review, supervisor PIN override (void/discount), stock opname. |
| **`CASHIER`** | Frontline POS | POS terminal operations, cash shift open/close, order creation, payments, receipt printing. |
| **`BARISTA` / `KITCHEN`** | Kitchen / Bar | Kitchen Display System (KDS) / order preparation status updates. |
| **`WAITER`** | Floor Service | Table orders and order serving. |

*(When expanding to multi-outlet/multi-brand in future phases, layer tenant scoping on top of these roles as documented in `docs/knowledge/access-control-hybrid-model.md`.)*

---

## 3. Lookup Endpoint Contract & Security Rules

All lookup endpoints MUST adhere to the following non-negotiable rules:

### A. Endpoint URI Convention
- Must be nested under the plural resource: `GET /api/v1/<resources>/lookup` (e.g. `GET /api/v1/users/lookup`, `GET /api/v1/categories/lookup`).

### B. Minimal, Safe Payload (Zero Data Leakage)
- **ALLOW**: Primary identifier (`id`), human-readable display label (`name` or `title`), and necessary operational fields (`role`, `code`).
- **STRICTLY FORBIDDEN**:
  - Passwords and PIN hashes (`password_hash`, `pin_hash`).
  - Personal Contact Info / PII (`email`, `phone`, `address`).
  - Financial & Margin Info (cost prices, gross margins).
  - Audit metadata (`created_at`, `updated_at`, `deleted_at`, `created_by`).

### C. Active Status Filtering by Default
- Lookup queries MUST default to filtering only active records (`status = 'ACTIVE'` or `is_active = true`).
- Deactivated or terminated employees and archived menu items must never appear in operational dropdowns.

### D. Pagination & Performance Guardrails
- Lookup endpoints MUST support pagination (`page`, `per_page`) and search (`search`).
- Never return unbounded queries without `LIMIT` to prevent memory exhaustion.
- Standard response uses `response.SuccessWithMeta` emitting nested `meta.pagination`.

---

## 4. Fiber v3 Routing Order (Critical Guardrail)

In Fiber v3, routes are matched sequentially in registration order. Parameterized routes (`/:id`) will greedily match sub-paths if registered first:

```go
// CORRECT: Specific static routes registered BEFORE parameterized routes
userGroup.Get("", h.List)
userGroup.Get("/lookup", h.GetLookup) // Matches /users/lookup
userGroup.Get("/:id", h.GetByID)      // Matches /users/<uuid>

// FATAL BUG: Parameterized route registered first
userGroup.Get("/:id", h.GetByID)      // Greedily captures "lookup" as :id parameter!
userGroup.Get("/lookup", h.GetLookup) // Dead route, never reached
```

---

## 5. Architectural Layer Separation for Lookups

1. **Domain Layer**:
   - Define minimal lookup struct (e.g., `UserLookup`).
   - Declare `GetLookup(ctx context.Context, filter Filter, params response.PaginationParams) ([]*Lookup, int64, error)` in domain repository interface.
2. **Infrastructure Layer**:
   - Execute selective projection (`.Select("id", "name", "role")`).
   - Enforce active status (`status = 'ACTIVE'`) and exclude hidden system roles (`DEVELOPER`).
   - Do NOT run unnecessary joins or preloads.
3. **Usecase Layer**:
   - Apply role/scope validation and return clean summary DTOs.
4. **Delivery Layer**:
   - Route protected by `middleware.Auth(jwtManager)` to verify authenticated identity.
   - Accessible by low-privilege roles to populate frontend components without permission errors.
