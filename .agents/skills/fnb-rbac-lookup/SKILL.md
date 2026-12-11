---
name: fnb-rbac-lookup
description: >-
  Architectural patterns and implementation recipes for Role-Based Access Control (RBAC),
  role scoping, and lightweight Lookup endpoints for UI comboboxes and dropdowns.
  Use when adding authorization checks, role guards, or UI reference/combobox endpoints.
---

# FnB RBAC & Lookup Endpoints Skill

This skill guides the AI agent when implementing Role-Based Access Control (RBAC) authorization checks and building lightweight, secure Lookup endpoints for UI dropdowns/comboboxes in the Redneck ERP backend.

> [!NOTE]
> Phase 1 operates as a **Single-Store** system. Do not add multi-tenant filters (`organization_id`, `brand_id`, `outlet_id`) unless the project explicitly enters a multi-outlet/multi-tenant phase.

---

## 1. Core Principle: Decoupling Management from Lookup

In FnB ERP systems, low-privilege roles (e.g. `CASHIER`, `BARISTA`, `WAITER`) must never be granted broad read access to administrative entity endpoints (such as `GET /users` or `GET /products`) because:
1. They expose sensitive PII and operational business metrics (passwords, PINs, email, phone, cost prices).
2. Administrative lists are paginated, heavy, and contain inactive or deleted records.

Instead, every domain that needs to be referenced in dropdowns/comboboxes MUST provide a dedicated, lightweight lookup endpoint (`GET /api/v1/<entities>/lookup`).

---

## 2. Phase 1 Single-Store Role Matrix

| Role | Access Level | Authorization Scope |
| :--- | :--- | :--- |
| **`DEVELOPER`** | System Bypass | Full technical access; hidden from UI lookups. |
| **`OWNER` / `ADMIN`** | Store Management | Full store configuration, catalog, staff, RBAC, and financial reports. |
| **`MANAGER` / `SUPERVISOR`** | Operational Management | Daily store operations, shift review, supervisor PIN override, stock opname. |
| **`CASHIER`** | Frontline POS | POS terminal operations, cash shift open/close, orders, payments. |
| **`BARISTA` / `KITCHEN`** | Kitchen / Bar | Kitchen Display System (KDS) / order preparation status updates. |
| **`WAITER`** | Floor Service | Table orders and serving status updates. |

---

## 3. Implementation Recipe: Adding a Lookup Endpoint

When adding a lookup endpoint for an entity (e.g. `User`, `Category`, `Product`):

### Step 1: Domain Layer (`internal/modules/<domain>/domain/`)
1. Define a minimal lookup domain struct:
   ```go
   // UserLookup represents a lightweight representation for UI dropdowns.
   type UserLookup struct {
       ID   string
       Name string
       Role Role
   }
   ```
2. Add lookup filter criteria:
   ```go
   type UserLookupFilter struct {
       Search string
       Role   *Role
   }
   ```
3. Add method to the repository interface:
   ```go
   type UserRepository interface {
       // ... other methods
       GetLookup(ctx context.Context, filter UserLookupFilter, params response.PaginationParams) ([]*UserLookup, int64, error)
   }
   ```

### Step 2: Infrastructure Layer (`internal/modules/<domain>/infrastructure/`)
1. Implement `GetLookup` with selective column projection and pagination:
   ```go
   func (r *userRepository) GetLookup(ctx context.Context, filter domain.UserLookupFilter, params response.PaginationParams) ([]*domain.UserLookup, int64, error) {
       var models []UserModel
       query := r.db.WithContext(ctx).
           Select("id", "name", "role").
           Where("status = ?", "ACTIVE").
           Where("role != ?", "DEVELOPER")

       if filter.Role != nil {
           query = query.Where("role = ?", *filter.Role)
       }

       var total int64
       if err := query.Count(&total).Error; err != nil {
           return nil, 0, err
       }

       if err := query.Order("name ASC").Offset(params.Offset()).Limit(params.PerPage).Find(&models).Error; err != nil {
           return nil, 0, err
       }

       results := make([]*domain.UserLookup, len(models))
       for i, m := range models {
           results[i] = &domain.UserLookup{
               ID:   m.ID,
               Name: m.Name,
               Role: domain.Role(m.Role),
           }
       }
       return results, total, nil
   }
   ```

### Step 3: Usecase Layer (`internal/modules/<domain>/usecase/`)
1. Create a clean Response DTO (zero sensitive fields):
   ```go
   type UserLookupResponse struct {
       ID   string `json:"id"`
       Name string `json:"name"`
       Role string `json:"role"`
   }
   ```
2. Implement usecase method returning lookup items and total count:
   ```go
   func (u *userUsecase) GetLookup(ctx context.Context, filter domain.UserLookupFilter, params response.PaginationParams) ([]*domain.UserLookup, int64, error) {
       return u.repo.GetLookup(ctx, filter, params)
   }
   ```

### Step 4: Delivery Layer (`internal/modules/<domain>/delivery/`)
1. Extract pagination and query parameters in handler:
   ```go
   func (h *UserHandler) GetLookup(c fiber.Ctx) error {
       params := response.ParsePagination(c)
       filter := domain.UserLookupFilter{
           Search: c.Query("search"),
       }
       results, total, err := h.uc.GetLookup(c.Context(), filter, params)
       if err != nil {
           return response.Fail(c, fiber.StatusInternalServerError, "INTERNAL_ERROR", "failed to fetch lookup")
       }
       meta := response.NewMeta(params.Page, params.PerPage, total)
       return response.SuccessWithMeta(c, fiber.StatusOK, "lookup fetched successfully", results, meta)
   }
   ```
2. **CRITICAL FIBER ROUTING RULE**: Register `/lookup` BEFORE `/:id`:
   ```go
   userGroup := router.Group("/users", middleware.Auth(jwtManager))
   userGroup.Get("", h.List)
   userGroup.Get("/lookup", h.GetLookup) // MUST BE BEFORE /:id
   userGroup.Get("/:id", h.GetByID)
   ```

---

## 4. RBAC Authorization Checklist

Before approving or generating endpoints:
- [ ] Is the endpoint purely for selection / dropdowns? Use `GET /<resource>/lookup`.
- [ ] Is the response free from sensitive fields (passwords, PINs, emails, phone, internal margins)?
- [ ] Does the query filter by active status (`status = 'ACTIVE'`) and exclude `DEVELOPER` by default?
- [ ] In Fiber delivery, is the `/lookup` route registered **before** `/:id`?
- [ ] Are low-privilege roles allowed to access `/lookup` without throwing 403 Forbidden?
- [ ] Are administrative actions (POST, PUT, DELETE, full GET) guarded by role/permission checks?
