# Database Schema Documentation (Phase 1 — Single-Store Offline-First POS)

Direktori ini berisi dokumentasi skema tabel PostgreSQL dalam format **DBML** (*Database Markup Language*), diorganisasikan per domain dan **satu file `.dbml` per tabel**, ditambah [schema.dbml](schema.dbml) sebagai gabungan lengkap untuk visualisasi ERD langsung (misalnya di [dbdiagram.io](https://dbdiagram.io)).

---

## Struktur Direktori

```text
docs/databases/
├── README.md
├── schema.dbml                          # Gabungan seluruh tabel Phase 1 (siap import ke dbdiagram.io)
├── rbac/
│   ├── roles.dbml                       # Online-Only
│   ├── permissions.dbml                 # Online-Only
│   └── role_permissions.dbml            # Online-Only
├── auth/
│   ├── users.dbml                       # Online-Only (menyimpan password_hash bcrypt)
│   ├── pos_staff_pins.dbml              # PowerSync Read-Only (PIN PBKDF2-HMAC-SHA256)
│   └── device_sessions.dbml             # Online-Only (refresh token tablet POS & revoke)
├── store/
│   ├── store_settings.dbml              # PowerSync Read-Only
│   └── payment_methods.dbml             # PowerSync Read-Only
├── catalog/
│   ├── categories.dbml                  # PowerSync Read-Only
│   ├── products.dbml                    # PowerSync Read-Only
│   ├── product_variants.dbml            # PowerSync Read-Only
│   ├── modifier_groups.dbml             # PowerSync Read-Only
│   ├── modifiers.dbml                   # PowerSync Read-Only
│   └── product_modifier_groups.dbml     # PowerSync Read-Only
└── pos/
    ├── cashier_shifts.dbml              # PowerSync Bidirectional (via Go API)
    ├── cash_movements.dbml              # PowerSync Bidirectional (via Go API)
    ├── pos_orders.dbml                  # PowerSync Bidirectional (via Go API)
    ├── pos_order_items.dbml             # PowerSync Bidirectional (via Go API)
    ├── pos_order_item_modifiers.dbml    # PowerSync Bidirectional (via Go API)
    ├── pos_payments.dbml                # PowerSync Bidirectional (via Go API)
    └── supervisor_override_logs.dbml    # PowerSync Bidirectional (via Go API)
```

---

## Ringkasan Konvensi Skema

1. **Single-Store Phase 1**: Belum menggunakan kolom `organization_id`, `brand_id`, atau `outlet_id`. Semua primary key menggunakan `uuid` (`gen_random_uuid()` atau UUID yang dibuat client POS saat offline).
2. **Presisi Keuangan**: Seluruh nominal uang disimpan sebagai `bigint` dalam satuan terkecil (misal Rupiah `50000`) berpasangan dengan `currency` (`IDR`). Tarif pajak/servis disimpan dalam *basis points* (`integer`, misal `1100` = `11.00%`).
3. **Pemisahan Keamanan Auth**:
   - `users` (`password_hash` bcrypt) dan `device_sessions` bersifat **Online-Only** dan dilarang masuk publikasi PowerSync.
   - `pos_staff_pins` (`pin_hash` PBKDF2-HMAC-SHA256 + random salt) di-sync **Read-Only** untuk login cepat kasir & Supervisor PIN Override saat offline.
4. **Soft Delete & Partial Unique Index**: Tabel utama menggunakan `deleted_at timestamptz` dengan unique index bersyarat `WHERE deleted_at IS NULL`.
5. **Price Snapshots**: Tabel transaksi POS (`pos_orders`, `pos_order_items`, `pos_order_item_modifiers`, `pos_payments`) menyimpan snapshot nama dan harga saat transaksi terjadi.
