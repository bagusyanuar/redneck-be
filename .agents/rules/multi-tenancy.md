# Tenancy & Store Scope Rules (Phase 1: Single-Store)

## 1. Current Phase Decision: Single-Store (1 Store)

Redneck ERP **Phase 1** operates as a **Single-Store** F&B system focused on offline-first POS operations.

* **Do NOT** add `organization_id`, `brand_id`, or `outlet_id` columns to Phase 1 tables unless explicitly instructed to begin multi-outlet or multi-tenant expansion.
* **Do NOT** force multi-tenant claims (`organization_id`, `brand_id`) on Phase 1 handlers or repositories.
* Store identity, address, tax/service charge defaults, and receipt header/footer settings are managed via a single store configuration entity (`store_settings`).

## 2. Future Expansion Blueprint (3-Tier Multi-Tenant FnB Hierarchy)

When the product later expands to multi-branch or multi-brand holding operations, it will evolve using the **3-Tier Hierarchy** documented in [docs/knowledge/multi-tenant-hierarchy.md](../../docs/knowledge/multi-tenant-hierarchy.md):

```text
Organization (Holding / Management Group)
    └── Brand (Concept / Business Unit)
          └── Outlet (Physical Store / Branch)
```

1. **Tier 1: `Organization`** — Holding company, consolidated finance, central procurement, central warehouse (`OWNER`, `FINANCE_HQ`, `CENTRAL_PURCHASING`).
2. **Tier 2: `Brand`** — Commercial brand concept, master menu, recipes/BOM, receipt branding (`BRAND_MANAGER`).
3. **Tier 3: `Outlet`** — Physical branch, POS terminals, shifts, tables, local stock (`BRANCH_MANAGER`, `CASHIER`, `BARISTA`, `KITCHEN`, `WAITER`).

All Phase 1 tables use UUID primary keys and versioned SQL migrations (`golang-migrate`) so adding scope foreign keys in a later phase remains clean and non-destructive.
