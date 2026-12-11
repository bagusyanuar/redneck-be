# Access Control Architecture Knowledge: Hybrid Model (Scoped RBAC + Contextual Policy Guards)

Dokumen ini adalah **Global Knowledge** untuk arsitektur pengontrolan akses (*Access Control*) pada Redneck ERP & POS Backend. Dokumen ini mendefinisikan keputusan arsitektural pemilihan model **Hybrid (Scoped Dynamic RBAC + Contextual Policy Guards / ABAC)**, membedah 3-layer evaluasi otorisasi, serta menjadi panduan implementasi bagi developer dan AI agent.

---

## 1. Latar Belakang & Keputusan Arsitektur

Dalam sistem Food & Beverage (FnB) ERP dan Point of Sale (POS), sistem otorisasi menghadapi tantangan unik:
1. **Multi-Cabang / Scope Isolation**: Kasir di Cabang A tidak boleh melihat atau memodifikasi transaksi di Cabang B, meskipun jabatan mereka sama-sama *"Kasir"*.
2. **Kebutuhan Frontline Cepat**: POS membutuhkan respon otorisasi instan (< 1 milidetik) agar tidak menghambat antrean kasir.
3. **User-Friendly Backoffice**: Owner restoran membutuhkan antarmuka pengelolaan peran yang sederhana (membuat nama peran dan mencentang izin akses dari tabel/matriks).
4. **Otorisasi Lapangan Kondisional**: Operasional kasir membutuhkan otorisasi fleksibel di tempat (*Supervisor PIN Override*) saat aksi terlarang seperti *Void* atau *Manual Discount* dilakukan.

### Solusi: HYBRID (Scoped RBAC + Contextual Policy Guards)
* **Komponen RBAC**: Mengelola kapabilitas teknis (*"What can you do?"*) melalui relasi Peran & Izin atomik, di-cache dalam memori dengan kecepatan $O(1)$.
* **Komponen ABAC & Scoping**: Mengelola wilayah data (*"Where can you do it?"*) melalui atribut hierarki/lokasi (misal `outlet_id`, atau 3-tier tenant IDs sesuai keputusan final) yang diinjeksikan ke filter query database.
* **Komponen Contextual Policy Guards**: Mengelola aturan situasional (*"When & Under what conditions?"*) seperti validasi PIN Supervisor di tempat untuk aksi terbatas (Void/Refund) dan pengecekan shift aktif.

---

## 2. Tiga Layer Evaluasi Otorisasi (The 3-Tier Security Layers)

```text
HTTP Request Masuk (Client POS / Backoffice)
     │
     ▼
┌────────────────────────────────────────────────────────┐
│ Layer 1: RBAC Capability Check ("WHAT")                │
│ - Apakah role user memiliki kode permission ini?       │
│ - Evaluasi: In-Memory Go Hashmap O(1) (< 1 mikrodetik) │
│ - Contoh: HasPermission(roleID, "pos:order:void")      │
└───────────────────────────┬────────────────────────────┘
                            │ Lolos (atau masuk ke Supervisor PIN Fallback)
                            ▼
┌────────────────────────────────────────────────────────┐
│ Layer 2: Scope / Tenant Isolation ("WHERE")            │
│ - Apakah data target berada di wilayah izin user?      │
│ - Evaluasi: GORM Query Scope Filter (DB Index)         │
└───────────────────────────┬────────────────────────────┘
                            │ Lolos
                            ▼
┌────────────────────────────────────────────────────────┐
│ Layer 3: Contextual Policy Guards ("WHEN & HOW")       │
│ - Evaluasi Aturan Kondisional & Status Bisnis:         │
│   1. Shift Status: Apakah shift kasir masih OPEN?      │
│   2. SPV Override: Jika Kasir tidak punya izin void,   │
│      apakah ada validasi PIN Supervisor dari SPV toko? │
│   3. Threshold: Apakah diskon melebihi persentase max? │
└───────────────────────────┬────────────────────────────┘
                            │ Lolos
                            ▼
                   Eksekusi Handler Usecase
```

---

## 3. Rincian Layer Otorisasi

### 3.1. Layer 1: RBAC Capability (Hak Akses Atomik)
* **Entitas**:
  * `permissions`: Daftar aksi atomik sistem dengan format standar `<module>:<resource>:<action>` (contoh: `pos:order:void`, `catalog:item:manage`, `inventory:stock:transfer`).
  * `roles`: Peran pengguna, baik bawaan sistem (*System Defaults*) maupun peran kustom.
  * `role_permissions`: Tabel penghubung (*junction table*) antara peran dan daftar izin.
* **Mekanisme Performa (In-Memory Cache)**:
  * Backend memuat pemetaan `role_id -> set of permissions` ke dalam memori (`map[string]map[string]bool` dilindungi `sync.RWMutex`), dan melakukan invalidasi saat permission diubah.

### 3.2. Layer 2: Scope Isolation
* Menyesuaikan model tenancy yang dipilih (misal 3-Tier `organization_id` / `brand_id` / `outlet_id` atau `outlet_id` saja pada single-tenant multi-outlet).
* Untuk Area Manager yang membawahi beberapa cabang, gunakan relasi `user_outlets` untuk membatasi perpindahan konteks cabang aktif.

### 3.3. Layer 3: Contextual Policy Guards (Skenario Lapangan FnB)
1. **Supervisor PIN Override (Kasus Void & Diskon Kasir)**:
   * Kasir (`CASHIER`) tidak memiliki izin `pos:order:void`.
   * POS mengirimkan request dengan header `X-Supervisor-PIN`.
   * Sistem memverifikasi PIN milik user berwenang di outlet yang sama dan mencatat rekam jejak ke `supervisor_override_logs`.
2. **Shift Readiness Guard**:
   * Aksi `pos:order:create` atau `pos:order:payment` mewajibkan sesi kasir aktif (`shift_id` berstatus `OPEN`).
3. **Price/Discount Threshold Guard**:
   * Diskon manual di atas batas persentase tertentu otomatis mewajibkan otorisasi tambahan dari Store Manager.

---

## 4. Pemisahan Endpoint Administrasi vs Operational Lookup

Mengacu pada [.agents/rules/rbac-lookup.md](../../.agents/rules/rbac-lookup.md):
1. **Administrative Endpoints (`GET /api/v1/<entities>`)**: Dilindungi `RequirePermission`, memuat data lengkap.
2. **Lookup Endpoints (`GET /api/v1/<entities>/lookup`)**: Bebas data sensitif, otomatis filter `status = 'ACTIVE'`, terisolasi scope pemanggil, dapat diakses peran frontline (`CASHIER`, `WAITER`) tanpa error `403`.

---

## 5. Panduan untuk Developer & AI Agent

Saat menambah modul atau endpoint baru di Redneck ERP:
1. **Tentukan Taksonomi Permission Baru**: Format `<module>:<resource>:<action>`.
2. **Pasang Middleware Sesuai Karakteristik Endpoint**: `RequirePermission(...)` atau `RequirePermissionOrSupervisorPIN(...)`, dan daftarkan `GET /<resource>/lookup` **sebelum** `/:id`.
3. **Enforce Scope Isolation pada Query**: Gunakan `pkg/contextutil` dan `pkg/gormscope`.
4. **Hindari Role Explosion**: Jangan membuat role terpisah per cabang; gunakan atribut scope untuk membatasi wilayah data.
