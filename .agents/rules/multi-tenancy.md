# Multi-Tenancy & FnB Hierarchy Rules (Reference Blueprint — Tenancy TBD)

> [!NOTE]
> **Status: Pending Decision (TBD)**
> The tenancy model for Redneck ERP (3-Tier Multi-Tenant `Organization -> Brand -> Outlet`, 2-Tier `Brand/Company -> Outlet`, or Single-Tenant Multi-Outlet) has **not yet been finalized**.
> Before designing tenant-scoped tables, adding `organization_id`/`brand_id`/`outlet_id` columns, or enforcing tenant filters in a new module, **confirm the target tenancy model with the user**.

If the project adopts the **3-Tier FnB Multi-Tenant Hierarchy**, follow this reference architecture:

```text
Organization (Holding / Management Group)
    └── Brand (Concept / Business Unit / Coffee Shop Brand)
          └── Outlet (Physical Store / Branch / Address)
```

For full architectural background, business context, and diagrams, read [docs/knowledge/multi-tenant-hierarchy.md](../../docs/knowledge/multi-tenant-hierarchy.md).

## 1. The Three Tiers (Reference)

1. **Tier 1: `Organization`**
   - Represents the legal entity / holding company / parent management group.
   - Handles group consolidated financials, master supplier accounts, central procurement, and central warehouse.
   - Roles: `OWNER`, `FINANCE_HQ`, `CENTRAL_PURCHASING`.
2. **Tier 2: `Brand`**
   - Represents the commercial brand / concept (e.g., "Senja Coffee", "Daily Coffee").
   - Belongs to an `organization_id`.
   - Owns master product catalog, recipes (BOM), brand categories, brand logo, and receipt branding.
   - Roles: `BRAND_MANAGER`.
3. **Tier 3: `Outlet`**
   - Represents the physical store/branch location.
   - Belongs to an `organization_id` AND a `brand_id`.
   - Owns POS devices, cash registers, cash shift floats, tables/QR layout, daily local stock, and receipts.
   - Roles: `BRANCH_MANAGER`, `CASHIER`, `BARISTA`, `KITCHEN`, `WAITER`.

## 2. Multi-Tenant Scoping & Query Isolation (When Multi-Tenancy Is Active)

* **Every Tenant Query Must Scope by Tenant Root (`organization_id`)**: NEVER perform cross-tenant queries without filtering by the active tenant boundary.
* **Brand-level Entities** (Products, Categories) filter by `organization_id` AND `brand_id` (if 3-Tier is used).
* **Outlet-level Entities** (POS Orders, Cash Shifts, Tables) filter by tenant root AND `outlet_id`.

## 3. User Identity & Scope

* When multi-tenancy is active, `users` carries the appropriate scope columns (`organization_id`, `brand_id`, `outlet_id`) matching the chosen tier model.
* Context claims (`pkg/contextutil` and `pkg/jwt`) must propagate the active scope IDs cleanly.
