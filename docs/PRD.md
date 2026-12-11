# Product Requirements Document (PRD) Global: Redneck F&B ERP & POS

> **Status Dokumen:** Draft Final (Fase 1)  
> **Bahasa & Target Pembaca:** Dokumen bisnis non-teknis untuk Pemilik Bisnis, Tim Produk, Operasional Toko, dan Tim Pengembang sebagai arah besar pembangunan produk Redneck F&B ERP & POS.

---

## 1. Visi & Latar Belakang Produk

**Redneck F&B ERP & POS** adalah sistem terpadu untuk membantu bisnis kuliner (kafe, *coffee shop*, restoran, dan kedai makan) mengelola operasional penjualan harian hingga pengendalian stok dan keuangan bisnis.

### Masalah di Lapangan yang Ingin Diselesaikan
1. **Kasir Lumpuh Saat Internet Bermasalah**: Banyak aplikasi kasir modern tidak bisa mencatat pesanan atau menerima pembayaran saat Wi-Fi toko lambat atau putus, sehingga antrean menumpuk dan pelanggan batal membeli.
2. **Kebocoran Kas & Pembatalan Tidak Terkontrol**: Sulit melacak selisih uang di laci kasir saat tutup shift, serta rawan penyalahgunaan diskon manual atau pembatalan pesanan (*void*) tanpa izin pengawas.
3. **Sulit Menghitung Keuntungan Bersih per Menu**: Banyak pemilik usaha tahu omzet harian, tetapi tidak tahu pasti berapa biaya bahan baku (HPP) yang terpakai dan selisih stok di dapur.
4. **Sistem Terpecah-pecah**: Bisnis sering memakai aplikasi kasir yang terpisah dari pembukuan stok dan manajemen cabang, sehingga pemilik harus merekap ulang secara manual.

### Arah Solusi Produk
Redneck dibangun secara bertahap agar cepat dipakai di toko (*time-to-market* cepat), namun memiliki pondasi yang rapi untuk berkembang menjadi sistem ERP F&B lengkap di masa depan.

---

## 2. Peta Jalan Pengembangan (Product Roadmap)

Pengembangan produk dibagi menjadi 3 fase utama:

| Fase | Fokus Utama | Skala Operasional | Hasil yang Dirasakan Pengguna |
| :--- | :--- | :--- | :--- |
| **Fase 1 (Fokus Saat Ini)** | **Kasir Pintar (POS) Offline-First** | **1 Toko** | Toko langsung bisa berjualan menggunakan aplikasi kasir tablet/HP dengan lancar, baik saat ada internet maupun mati total, lengkap dengan laporan penjualan dan kontrol shift kasir. |
| **Fase 2** | **Dapur, Meja & Inventori HPP** | **1 Toko** | Pengelolaan denah meja, tampilan pesanan khusus dapur/bar, pencatatan bahan baku & resep per menu, pemotongan stok otomatis, serta perhitungan HPP dan margin keuntungan. |
| **Fase 3** | **Ekspansi Multi-Cabang & Multi-Merek** | **Multi-Cabang / Grup Usaha** | Satu pemilik atau grup usaha bisa mengelola banyak cabang dan banyak merek sekaligus dari satu pusat kontrol, termasuk gudang pusat, transfer stok antar cabang, dan laporan keuangan gabungan. |

---

## 3. Pengguna Utama & Perannya

### Pengguna di Fase 1 (1 Toko)
1. **Pemilik Toko (Owner)**
   - Mengatur profil toko, daftar menu & harga, metode pembayaran, hak akses karyawan, serta memantau laporan penjualan dan kinerja toko.
2. **Manajer Toko / Supervisor**
   - Mengawasi operasional harian, memeriksa laporan shift kasir, serta memberikan persetujuan langsung di kasir (via PIN pengawas) untuk aksi sensitif seperti pembatalan pesanan (*void*) atau diskon khusus.
3. **Kasir**
   - Membuka dan menutup shift kasir, mencatat pesanan pelanggan, memproses pembayaran, serta mencetak struk dan tiket pesanan ke dapur/bar.
4. **Barista / Staf Dapur** *(persiapan Fase 1–2)*
   - Menerima daftar pesanan yang harus dibuat (melalui cetakan tiket dapur di Fase 1, dan layar antrean dapur di Fase 2).
5. **Pelayan (*Waiter*)** *(opsional di Fase 1–2)*
   - Membantu mencatat pesanan tamu yang duduk di meja.

---

## 4. Ruang Lingkup Fitur Fase 1 (POS 1 Toko — Tetap Jalan Tanpa Internet)

### 4.1. Pengaturan Toko & Identitas Struk
- Pengelola dapat mengatur nama toko, alamat, nomor telepon, dan catatan kaki (*footer*) yang tampil di struk belanja (misalnya info Wi-Fi atau ucapan terima kasih).
- Pengaturan pajak restoran (PB1/PPN) dan biaya layanan (*service charge*), termasuk apakah harga menu sudah termasuk pajak atau ditambahkan di akhir.
- Pengaturan daftar metode pembayaran yang diterima toko (Tunai, QRIS, Kartu Debit/Kredit, Transfer).

### 4.2. Manajemen Menu & Kategori
- Pengelolaan kategori menu (misalnya: *Coffee, Non-Coffee, Makanan Berat, Pastry*).
- Pengelolaan produk: nama menu, foto, deskripsi singkat, harga jual, dan kategori.
- Dukungan **Varian & Tambahan (*Modifiers*)**:
  - Contoh varian: *Hot / Iced*, *Regular / Large*.
  - Contoh tambahan: *Extra Shot Espresso, Gula Aren, Oat Milk, Level Pedas*.
- Pengaturan status ketersediaan menu (**Tersedia** atau **Habis / Nonaktif**) agar kasir tidak menjual menu yang bahannya sedang kosong.

### 4.3. Manajemen Karyawan & Akses Cepat Kasir
- Pemilik/Manajer dapat mendaftarkan akun staf beserta perannya (Manajer, Kasir, Barista, Pelayan).
- **Aktivasi Perangkat Sekali di Awal**: Tablet atau perangkat kasir baru cukup diaktifkan satu kali saat ada koneksi internet oleh Pemilik/Manajer. Setelah aktif, perangkat siap dipakai operasional harian termasuk saat internet mati.
- **Login & Ganti Shift Cepat dengan PIN**: Di perangkat kasir yang dipakai bergantian antar shift, kasir cukup memasukkan PIN 4–6 digit untuk masuk atau berganti giliran kerja tanpa perlu mengetik email dan kata sandi panjang — dan proses ini tetap berjalan normal meskipun internet sedang terputus.
- **Cabut Akses Perangkat**: Apabila tablet kasir hilang, rusak, atau tidak lagi digunakan, Pemilik dapat memutus akses perangkat tersebut dari jarak jauh agar tidak bisa lagi menerima pembaruan data atau mengirim transaksi.
- Data pribadi karyawan (seperti email atau nomor telepon) tidak muncul di layar pilihan umum kasir demi menjaga privasi.

### 4.4. Pengelolaan Shift Kasir (*Cash Shift*)
- **Buka Shift**: Sebelum melayani pembeli, kasir wajib membuka shift dan mencatat uang modal awal di laci kasir (*cash float*).
- **Pencatatan Kas Masuk/Keluar**: Jika ada pengeluaran kecil mendadak dari laci kasir (misalnya beli es batu atau galon air), kasir dapat mencatatnya beserta alasan agar uang laci tetap terlacak.
- **Tutup Shift**: Di akhir giliran kerja, kasir menghitung jumlah uang fisik yang ada di laci, lalu sistem membandingkannya dengan catatan transaksi tunai selama shift berlangsung dan mencatat apabila ada selisih (*kurang/lebih*).

### 4.5. Transaksi Kasir & Pencetakan Struk
- Pemilihan jenis pesanan: **Makan di Tempat (*Dine-in*)**, **Bawa Pulang (*Takeaway*)**, atau **Pesan Antar (*Delivery*)**.
- Penambahan item menu, pemilihan varian/*modifier*, jumlah porsi, dan catatan khusus pelanggan (contoh: *"sedikit es, tanpa gula"*).
- Penerapan **Diskon**:
  - Diskon otomatis/preset yang sudah ditentukan toko.
  - Diskon manual oleh kasir (dengan batas tertentu; jika melebihi batas wajib persetujuan PIN Supervisor).
- **Pembayaran Fleksibel**: Mendukung pembayaran penuh maupun pembayaran terpisah (*split payment*, misalnya sebagian tunai dan sebagian QRIS), serta hitung uang kembalian otomatis untuk pembayaran tunai.
- **Cetak Struk & Tiket Dapur**:
  - Mencetak struk pembayaran untuk pelanggan.
  - Mencetak tiket pesanan terpisah langsung ke printer dapur/bar agar barista atau koki langsung bisa menyiapkan pesanan.
- **Pembatalan Pesanan (*Void*)**: Pesanan yang sudah masuk hanya bisa dibatalkan dengan alasan yang jelas dan persetujuan PIN Supervisor, serta tercatat dalam riwayat audit.

### 4.6. Kemampuan Bekerja Tanpa Internet (*Offline-First*)
- **Menu Selalu Tersedia**: Seluruh daftar menu, harga, kategori, varian, dan pengaturan toko tersimpan di dalam perangkat kasir dan otomatis diperbarui setiap kali pengelola melakukan perubahan saat terhubung ke internet.
- **Jualan Lancar Saat Internet Mati**: Jika koneksi internet toko terputus selama berjam-jam (atau bahkan seharian), kasir **tetap bisa**:
  1. Membuka dan menutup shift kasir.
  2. Mencatat pesanan baru, mengubah detail pesanan, dan memproses pembayaran.
  3. Mencetak struk pelanggan dan tiket pesanan dapur melalui printer lokal toko (Bluetooth / jaringan lokal toko).
- **Sinkronisasi Otomatis**: Saat koneksi internet kembali menyala, seluruh transaksi yang dibuat selama offline otomatis terkirim ke server pusat secara berurutan tanpa kasir perlu memasukkan ulang satu per satu.
- **Perlindungan Data & Anti-Duplikasi**: Jika internet putus-nyambung di tengah proses pengiriman data, sistem menjamin satu transaksi tidak akan tercatat ganda.

### 4.7. Laporan Penjualan & Pemantauan Pemilik
- **Ringkasan Penjualan Harian/Periode**: Total omzet kotor, total diskon, pajak, omzet bersih, dan jumlah transaksi.
- **Rincian Metode Pembayaran**: Perbandingan pemasukan Tunai, QRIS, Kartu, dan Transfer untuk memudahkan rekonsiliasi bank.
- **Laporan Produk Terlaris**: Daftar menu dan kategori dengan penjualan tertinggi.
- **Laporan Shift & Audit Pembatalan**: Memantau rekap setiap shift kasir (termasuk selisih kas) serta daftar transaksi yang dibatalkan (*void*) dan siapa supervisor yang menyetujuinya.

---

## 5. Aturan Bisnis Penting

1. **Harga Struk Bersifat Mengunci (*Price Snapshot*)**:
   - Apabila pemilik toko mengubah harga kopi di pusat saat perangkat kasir sedang offline, transaksi yang sudah dibayar tamu menggunakan harga lama **tetap dianggap sah** dan tercatat sesuai nominal yang dibayar tamu. Perubahan harga baru berlaku di kasir setelah perangkat menerima pembaruan data.
2. **Keamanan & Privasi Kredensial**:
   - Kata sandi utama akun pengelola tidak pernah disimpan atau disalin ke perangkat kasir.
   - Akun teknis pengembang (*Developer*) disembunyikan dari daftar staf di operasional toko.
   - Transaksi penjualan yang sudah tercatat di perangkat kasir terverifikasi saat offline tetap diterima ke pembukuan pusat apabila internet kembali menyala, meskipun kasir yang bertugas kebetulan baru dinonaktifkan sementara perangkat sedang offline.
3. **Kesesuaian Waktu & Nomor Struk**:
   - Setiap transaksi offline tetap memiliki nomor struk unik sehingga tidak bertabrakan meskipun toko memakai lebih dari satu perangkat kasir sekaligus saat internet mati.
4. **Menjaga Kinerja Perangkat Kasir**:
   - Perangkat kasir hanya menyimpan riwayat transaksi aktif dan periode terkini agar aplikasi di tablet tetap ringan dan cepat meskipun toko sudah beroperasi bertahun-tahun, sementara seluruh riwayat jangka panjang tersimpan aman di pusat.

---

## 6. Rencana Fase Selanjutnya (Di Luar Ruang Lingkup Fase 1)

Fitur-fitur berikut **sengaja tidak dimasukkan ke Fase 1** agar peluncuran POS lebih cepat dan stabil, namun sudah diperhitungkan dalam rancangan produk:

### Fase 2: Operasional Lanjutan & ERP Dapur (1 Toko)
- Manajemen meja (*table layout*, pindah meja, gabung meja, *open bill* / bayar belakangan).
- Layar Antrean Dapur / *Kitchen Display System* (KDS) di tablet dapur & bar.
- Master Satuan (UoM) & konversi satuan (karton $\rightarrow$ kotak $\rightarrow$ ml/gram).
- Master Bahan Baku, Resep Menu (*Bill of Materials*), dan perhitungan otomatis HPP (*Food Cost*).
- Pencatatan pemotongan stok otomatis dari setiap penjualan, *stock opname*, bahan rusak/terbuang (*waste*), dan pembelian ke supplier (*Purchase Order*).

### Fase 3: Ekspansi Multi-Cabang & Multi-Merek
- Pengelolaan beberapa cabang (*outlet*) di bawah satu bisnis, lengkap dengan harga khusus per cabang dan laporan per cabang.
- Pengelolaan beberapa merek berbeda dalam satu grup usaha (*Holding Organization $\rightarrow$ Brand $\rightarrow$ Outlet*).
- Gudang Pusat (*Central Warehouse*) dan transfer stok antar cabang.

---

## 7. Kriteria Keberhasilan Fase 1

Fase 1 dianggap berhasil dan siap dipakai operasional penuh apabila:
1. Kasir dapat menyelesaikan transaksi standar dari memilih menu hingga cetak struk dalam waktu **di bawah 30 detik**.
2. Aplikasi kasir tetap berfungsi **100% normal untuk transaksi penjualan dan cetak struk/tiket dapur saat internet dimatikan**, dan seluruh data tersinkron rapi ketika internet dinyalakan kembali tanpa duplikasi maupun data hilang.
3. Rekap uang tunai di laporan tutup shift sesuai dengan alur kas fisik laci kasir.
4. Pemilik toko dapat melihat laporan omzet dan riwayat transaksi secara akurat begitu perangkat kasir terhubung ke internet.
