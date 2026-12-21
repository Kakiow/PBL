# LAPORAN AKHIR PROYEK PBL
## SIMKAS: Sistem Informasi Manajemen Kas dan Keuangan Berbasis Web untuk Kelas dan Organisasi Skala Kecil

**Politeknik Negeri Malang — Jurusan Teknologi Informasi**
**Program Studi D-IV Teknik Informatika — Kelas TI-2G — Kelompok 7**
**Tahun Akademik 2026/2027**

| Nama Anggota | NIM | Peran |
| :--- | :---: | :--- |
| Ibni Andarta | 254107020258 | Project Manager |
| Muhammad Ferdi Afiyanto | 254107020122 | UI/UX Designer |
| Muhammad Nur Rochman | 254107020121 | Frontend Developer |
| Oktavian Kusuma Al Ghifari | 254107020239 | Backend Developer |

| Mata Kuliah Terintegrasi | Dosen Pengampu |
| :--- | :--- |
| Basis Data Lanjut | Yoppy Yunhasnawa, S.ST., M.Sc. |
| Desain dan Pemrograman Web | Endah Septa Sintiya, S.Pd., M.Kom. |
| Manajemen Proyek | Titis Octary Satrio, S.ST., M.MT. |
| Sistem Informasi Manajemen | Dr. Indra Dharma Wijaya, S.T., M.MT. |

**Mitra pengguna:** Formadiksi Polinema (Ketua Umum dan Bendahara Umum sebagai narasumber)
**Repositori:** [github.com/Kakiow/PBL](https://github.com/Kakiow/PBL) (branch `main`, pengembangan di `IbniCoba`)
**Aplikasi live:** [pbl.ibni.me](https://pbl.ibni.me) (utama) · [pblOrb.ibni.me](https://pblOrb.ibni.me) (cadangan)
**Tanggal penyusunan:** 21 Desember 2026

---

## Daftar Isi

- [Ringkasan Eksekutif](#ringkasan-eksekutif)
- [Bab 1. Pendahuluan](#bab-1-pendahuluan)
- [Bab 2. Analisis Kebutuhan dan Perancangan](#bab-2-analisis-kebutuhan-dan-perancangan)
- [Bab 3. Implementasi](#bab-3-implementasi)
- [Bab 4. Pengujian dan Evaluasi](#bab-4-pengujian-dan-evaluasi)
- [Bab 5. Pengelolaan Proyek](#bab-5-pengelolaan-proyek)
- [Bab 6. Penutup](#bab-6-penutup)
- [Lampiran](#lampiran)

---

## Ringkasan Eksekutif

Pengelolaan kas di organisasi mahasiswa seperti Formadiksi Polinema masih memakai kombinasi buku kas, Excel, dan WhatsApp. Bendahara harus mencocokkan bukti transfer satu per satu dari chat lalu merekap ulang ke spreadsheet, Ketua tidak bisa melihat saldo terkini, dan anggota sering lupa apakah iurannya sudah dibayar.

SIMKAS menyatukan alur itu dalam satu aplikasi web berbasis grup. Alur intinya:

![Alur inti SIMKAS dari tagihan sampai laporan](../gambar/alur-inti.png)

Aplikasi dibangun dengan **PHP native 8.3 + PostgreSQL 16 + CSS/JS vanilla** tanpa framework dan tanpa build step. Hasil akhirnya terdiri dari 58 berkas PHP (±6.400 baris), 24 berkas CSS (±6.900 baris), 16 berkas JavaScript (±2.700 baris), dan satu skema SQL berisi 10 tabel, 5 tipe ENUM, serta 11 indeks.

**Status capaian:** 15 dari 16 kebutuhan fungsional selesai dan teruji. Satu kebutuhan, **FR-11 (filter transaksi per kategori/periode di halaman Transaksi)**, belum diimplementasikan; halaman `transaksi/index.php` masih menampilkan seluruh transaksi grup tanpa filter. Rekap per rentang tanggal tetap tersedia lewat halaman Laporan. Seluruh 5 masukan dosen pada Milestone 1 sudah ditindaklanjuti, dan aplikasi berjalan di dua server publik.

---

## Bab 1. Pendahuluan

### 1.1 Latar Belakang

Hasil wawancara dengan pengurus dan anggota Formadiksi Polinema:

| Responden | Temuan Utama |
| :--- | :--- |
| Bendahara | Waktu habis untuk memverifikasi bukti transfer yang menumpuk di WhatsApp satu per satu, lalu merekap ulang ke Excel. |
| Ketua Organisasi | Sulit memantau arus kas masuk-keluar secara real-time saat menyiapkan acara atau program kerja. |
| Anggota | Sering lupa apakah sudah membayar kas karena tidak ada catatan yang bisa dicek sendiri. |

Proses yang terpisah-pisah ini rawan salah nominal, transaksi ganda, dan bukti pembayaran yang tercecer.

### 1.2 Rumusan Masalah

1. Bagaimana menyatukan pencatatan kas ke satu sumber data terpusat sehingga bukti transfer tidak lagi menumpuk di WhatsApp dan rekap tidak lagi dikerjakan manual di Excel?
2. Bagaimana menyajikan arus kas (pemasukan dan pengeluaran) secara real-time agar Ketua dapat mengontrol anggaran kegiatan?
3. Bagaimana menyediakan catatan kewajiban dan riwayat pembayaran yang transparan dan bisa diakses anggota secara mandiri?

### 1.3 Tujuan

1. Mengotomatiskan alur kas dari penagihan, unggah bukti, hingga verifikasi Bendahara.
2. Menyediakan dashboard yang menampilkan saldo, total pemasukan, total pengeluaran, dan transaksi terbaru.
3. Memberi anggota akses mandiri ke status tagihan dan riwayat pembayarannya.
4. Menerapkan kontrol akses berbasis peran (RBAC): Admin, Bendahara, Anggota, per grup.
5. Menghasilkan laporan keuangan siap cetak (PDF) dan siap olah (XLSX).

### 1.4 Ruang Lingkup

**Dikerjakan:**
- Sistem multi-grup dengan kode undangan 8 karakter yang dibuat otomatis.
- Autentikasi berbasis sesi, pembatas brute-force, dan reset password lewat email (Brevo).
- Peran Admin/Bendahara/Anggota per grup dengan aturan tepat satu Admin.
- Tagihan dengan sasaran semua anggota atau anggota terpilih.
- Pembayaran Tunai/Transfer/E-Wallet/QRIS dengan unggah bukti (maks. 5 MB).
- Verifikasi Setujui/Tolak (alasan wajib) dan pencatatan pemasukan otomatis.
- Pencatatan pemasukan/pengeluaran manual dengan kategori teks bebas.
- Dashboard, laporan per rentang tanggal, ekspor XLSX native, dan cetak PDF A4.
- Landing page publik dengan demo interaktif tiga peran.

**Tidak dikerjakan:**
- Integrasi payment gateway (Midtrans/Xendit) atau API mutasi bank; keabsahan uang tetap diperiksa manual oleh Bendahara.
- Akuntansi korporat (jurnal ganda, neraca, pajak, payroll, investasi).

**Asumsi dan batasan:** pengguna memakai peramban modern dengan koneksi internet; proyek dikerjakan 4 orang selama 16 minggu; deployment memakai infrastruktur skala terbatas untuk demo dan pengujian.

### 1.5 Pemangku Kepentingan

| Pemangku Kepentingan | Kepentingan | Strategi Pelibatan |
| :--- | :--- | :--- |
| Bendahara | Verifikasi cepat dan laporan rekap tanpa Excel | *Manage closely* |
| Ketua Organisasi | Saldo terkini untuk kontrol anggaran | *Keep satisfied* |
| Anggota | Melihat tagihan, membayar, dan mengecek status | *Keep informed* |
| Dosen Pengampu PBL | Kesesuaian dengan kaidah manajemen proyek dan capaian mata kuliah | *Manage closely* |
| Tim Pengembang | Sistem stabil, aman, dan selesai tepat waktu | *Key players* |

### 1.6 Kriteria Keberhasilan

| ID | Kriteria | Tolok Ukur | Status |
| :--- | :--- | :--- | :--- |
| K1 | Pencatatan kas terpusat | Tagihan, bukti, verifikasi, dan transaksi berada di satu basis data relasional | Tercapai |
| K2 | Rekap otomatis | Pembayaran disetujui langsung masuk ke tabel `transaksi` | Tercapai |
| K3 | Pemantauan arus kas | Dashboard menghitung saldo, pemasukan, pengeluaran secara langsung dari data | Tercapai |
| K4 | Transparansi anggota | Anggota melihat status Belum bayar / Menunggu / Lunas / Ditolak | Tercapai |
| K5 | Pengendalian akses | Tidak ada kebocoran akses lintas peran maupun lintas grup | Tercapai (uji guard URL) |
| K6 | Laporan siap distribusi | XLSX valid di Excel/LibreOffice dan PDF A4 rapi | Tercapai |
| — | Waktu muat < 3 detik (proposal) | Diukur dengan PageSpeed Insights/GTmetrix | Belum ada hasil pengukuran terdokumentasi |

---

## Bab 2. Analisis Kebutuhan dan Perancangan

### 2.1 Aktor dan Hak Akses

| Aktor | Peran | Kemampuan Utama |
| :--- | :--- | :--- |
| Pengunjung | Belum login | Landing page + demo, daftar, masuk, lupa/reset password |
| Admin | Tepat 1 per grup | Semua hak Bendahara + ubah peran anggota, edit grup dan info pembayaran, hapus grup |
| Bendahara | 1 atau lebih per grup | Buat/edit/hapus tagihan, verifikasi pembayaran, kelola transaksi, laporan dan ekspor |
| Anggota | Anggota biasa | Gabung/keluar grup, lihat anggota, bayar tagihan, lihat transaksi (read-only), kelola profil |

Hak akses menu dipusatkan di `akses_menu()` dan `menu_nav()` (`includes/helpers.php`). Tanpa grup aktif hanya Dashboard, Grup, dan Profil yang tampil. Menu Laporan hanya untuk Admin dan Bendahara.

### 2.2 Kebutuhan Fungsional (Status Akhir)

| ID | Kebutuhan | Status | Implementasi |
| :--- | :--- | :--- | :--- |
| FR-01 | Autentikasi | Selesai | `auth/`: daftar, masuk, keluar, lupa/reset password, limit 5 gagal/10 menit |
| FR-02 | Kelola grup | Selesai | `grup/`: buat, gabung via kode, pilih grup aktif, favorit, edit, hapus, keluar |
| FR-03 | Kelola anggota | Selesai | `anggota/index.php`: filter peran, pencarian, ubah peran dengan guard 1 Admin |
| FR-04 | Kewajiban bayar | Selesai | `tagihan/tambah.php`, `edit.php`, `hapus.php`, sasaran semua/pilih anggota |
| FR-05 | Status tagihan | Selesai | `label_status()` + `kelas_status()`: Belum bayar, Menunggu, Lunas, Ditolak |
| FR-06 | Metode bayar | Selesai | Kartu Tunai/Transfer/E-Wallet/QRIS di `tagihan/bayar.php` |
| FR-07 | Unggah bukti | Selesai | `includes/bukti.php`: MIME biner JPG/PNG/PDF, maks. 5 MB, nama acak |
| FR-08 | Verifikasi bukti | Selesai | `pembayaran/index.php`: tab Menunggu/Riwayat, pratinjau, Setujui/Tolak + alasan |
| FR-09 | Otomasi pemasukan | Selesai | Insert `transaksi` Pemasukan di dalam transaksi DB saat disetujui |
| FR-10 | Catat pengeluaran | Selesai | `transaksi/tambah.php`/`edit.php` (Admin & Bendahara) |
| FR-11 | Filter transaksi | **Belum** | `transaksi/index.php` belum punya filter kategori/periode |
| FR-12 | Kelola kategori | Selesai (diubah) | Kategori teks bebas, *find-or-create* via `kategori_id_untuk()` |
| FR-13 | Dashboard | Selesai | `index.php`: saldo, pemasukan, pengeluaran, anggota, 5 transaksi terakhir, tagihan saya |
| FR-14 | Rekap laporan | Selesai (diubah) | Rentang tanggal bebas `mulai`–`selesai` (default awal bulan s.d. hari ini) |
| FR-15 | Ekspor laporan | Selesai | XLSX native (`includes/xlsx.php`) dan PDF via `window.print()` + `print.css` |
| FR-16 | Otorisasi RBAC | Selesai | `cek_role()`, `akses_menu()`, `boleh_kelola_transaksi()`, validasi keanggotaan grup |

**Perubahan dari proposal:**
- Tabel `akun_dana` (sumber dana) dari rancangan awal tidak dipakai. Info rekening/e-wallet dipindah ke kolom `grup.info_pembayaran`.
- Tabel `kewajiban_pembayaran`/`anggota_kewajiban` diganti nama menjadi `tagihan`/`tagihan_anggota`.
- UI kelola kategori diganti kategori teks bebas agar pencatatan lebih cepat; tabel `kategori` tetap dipakai.
- Rekap harian/mingguan/bulanan disederhanakan menjadi satu filter rentang tanggal yang mencakup ketiganya.
- Login memakai email saja (proposal menyebut email atau username).

### 2.3 Kebutuhan Non-Fungsional

| ID | Kategori | Realisasi |
| :--- | :--- | :--- |
| NFR-01 | Security | Bcrypt (`password_hash` `PASSWORD_DEFAULT`), PDO prepared statement di semua query, escaping output `e()`, token CSRF di semua form POST, cookie sesi `HttpOnly` + `SameSite=Lax` + `Secure` saat HTTPS |
| NFR-02 | Authorization | Setiap halaman memuat `includes/auth.php` (guard login + stempel password); aksi diperiksa terhadap peran di grup aktif |
| NFR-03 | Performance | Agregasi di SQL (`SUM ... FILTER`, `COUNT(*) FILTER`, `LATERAL`), tanpa query di dalam loop template, 11 indeks, tanpa framework/build step. Target < 3 detik belum diukur formal |
| NFR-04 | Usability | Responsif: sidebar jadi drawer di ponsel dan rail di desktop, tabel jadi kartu bertumpuk ≤640px, datepicker jadi bottom sheet di ponsel |

### 2.4 Use Case

Dokumen rinci ada di `ux-flows/use-cases.md` dan viewer `ux-flows/flow-viewer.html`.

| ID | Use Case | Aktor |
| :--- | :--- | :--- |
| UC-001 | Autentikasi, pendaftaran, dan reset password | Pengunjung, Sistem, Brevo |
| UC-002 | Onboarding, buat/gabung, dan kelola grup | Pengguna, Admin |
| UC-003 | Manajemen anggota dan peran | Admin (tulis), semua (baca) |
| UC-004 | Pembuatan dan pengelolaan tagihan | Admin, Bendahara |
| UC-005 | Pembayaran tagihan | Anggota (dan pengelola sebagai pembayar) |
| UC-006 | Verifikasi pembayaran dan pencatatan kas otomatis | Admin, Bendahara |
| UC-007 | Transaksi kas dan ekspor laporan | Admin, Bendahara; Anggota read-only |
| UC-008 | Profil, foto profil, dan keamanan edit | Pengguna login |

### 2.5 Alur Bisnis

SIMKAS tidak mengubah urutan kerja kas organisasi; yang berubah adalah tempat data disimpan dan siapa yang mencatatnya.

![Perbandingan alur bisnis kas sebelum dan sesudah SIMKAS](../gambar/alur-bisnis.png)

**Siklus status.** Setiap tagihan anggota dan setiap pengajuan pembayaran memiliki status sendiri. Pengajuan yang ditolak tidak menghapus riwayat; anggota membuat pengajuan baru sehingga jejak verifikasi tetap tersimpan.

![Siklus status tagihan anggota dan pembayaran](../gambar/siklus-status.png)

Diagram rinci alur sebelum dan sesudah SIMKAS dari dokumen perancangan disajikan berikut ini.

### 2.6 Arsitektur Sistem

Arsitektur monolitik modular: satu folder per fitur dengan `index.php` sebagai pintu masuk dan pustaka bersama di `includes/`. Diagram: `diagrams/gambar_2_2_susunan_komponen_vertikal.svg`.

| Lapisan | Lokasi | Peran |
| :--- | :--- | :--- |
| Halaman modul | `auth/`, `grup/`, `anggota/`, `tagihan/`, `pembayaran/`, `transaksi/`, `laporan/`, `profil/`, `index.php`, `landing.php` | Proses GET/POST dan render tampilan |
| Pustaka bersama | `includes/` | Sesi, guard, helper, tagihan, bukti, XLSX, limiter login, reset password, kerangka header/sidebar/footer |
| Konfigurasi | `config/koneksi.php`, `config/mail.php` | PDO PostgreSQL (env `DB_*`), API Brevo |
| Basis data | PostgreSQL 16 | 10 tabel, integritas referensial |
| Aset statis | `assets/css/`, `assets/js/` | CSS modular per komponen, JS vanilla per halaman |
| Penyimpanan | `storage/uploads/`, `storage/avatars/` | Bukti pembayaran (diakses lewat `pembayaran/bukti.php`) dan foto profil |
| Tugas terjadwal | `cron/bersihkan_bukti.php` | Hapus bukti 5 hari setelah tenggat |

### 2.7 Rancangan Basis Data

Skema berada di `database/01_schema.sql`. ERD: `diagrams/gambar_2_3_erd_simkas.svg`, `erd/erd-viewer.html`; PDM: `pdm/pdm-simkas.md`.

| Tabel | Fungsi | Relasi Penting |
| :--- | :--- | :--- |
| `pengguna` | Akun, hash password, foto profil | — |
| `reset_password` | Token reset (SHA-256), kedaluwarsa, waktu pakai | N:1 `pengguna` (CASCADE) |
| `percobaan_login` | Log gagal login per email + IP | — |
| `grup` | Nama, kode unik, deskripsi, info pembayaran | — |
| `anggota_grup` | Keanggotaan + `peran_enum` | UNIQUE (`id_grup`, `id_pengguna`) |
| `kategori` | Kategori per grup + jenis kas | N:1 `grup` (CASCADE) |
| `tagihan` | Judul, jumlah, tenggat, `sasaran_semua` | N:1 `grup` (CASCADE) |
| `tagihan_anggota` | Beban tagihan per anggota + status | UNIQUE (`id_tagihan`, `id_pengguna`) |
| `pembayaran` | Jumlah, metode, bukti, status, verifikator, catatan | N:1 `tagihan_anggota` |
| `transaksi` | Buku kas pemasukan/pengeluaran | `id_pembayaran` UNIQUE (1:1 ke pembayaran); kategori/pengguna RESTRICT |

**Prinsip desain:** normalisasi 3NF, primary key `BIGSERIAL`, uang `DECIMAL(12,2)` dengan `CHECK (jumlah >= 0)`, 5 tipe ENUM (`peran_enum`, `jenis_kas_enum`, `status_tagihan_anggota_enum`, `metode_pembayaran_enum`, `status_pembayaran_enum`), dan 11 indeks pada kolom yang sering difilter (grup, pengguna, status, tanggal transaksi, email+IP login).

### 2.8 Rancangan Antarmuka

- **Prototipe:** Figma (Login, Dashboard per peran, Kelola grup, Peran & kategori, Tagihan, Antrean verifikasi, Input pengeluaran, Pembayaran anggota, Laporan) pada proposal.
- **Wireframe dan flow:** 24 layar terpetakan di `ux-flows/UX-FLOWS.md`.
- **Sistem desain** (`DESIGN.md`, `.impeccable/design.json`): navy `#2F4A7A` di atas putih, garis rambut 1px, angka tabular; hijau hanya untuk uang yang benar-benar masuk (Lunas/Disetujui), kuning tua untuk Menunggu.
- **Konvensi UI:** teks berbahasa Indonesia dengan huruf kalimat, tanpa eyebrow di atas judul, tanggal tampil "24 Okt 2026", konfirmasi aksi berbahaya lewat `data-konfirmasi`, notifikasi toast.

---

## Bab 3. Implementasi

### 3.1 Teknologi

| Komponen | Teknologi | Alasan |
| :--- | :--- | :--- |
| Server-side | PHP 8.3 native (PDO) | Sesuai materi kuliah, mudah dibaca, tanpa dependensi Composer |
| Basis data | PostgreSQL 16 | Transaksi ACID, ENUM, `FILTER`, `LATERAL`, `FOR UPDATE` |
| Web server | Nginx + PHP-FPM | Ringan, proteksi direktori lewat aturan `location` |
| Frontend | HTML5, CSS3 modular, JavaScript vanilla | Tanpa framework dan build step |
| Ekspor | OOXML via `ZipArchive` | XLSX valid tanpa PhpSpreadsheet |
| Email | API transaksional Brevo | Kirim tautan reset password |
| Infrastruktur | Linux server, Docker/OrbStack, Cloudflare Tunnel, Tailscale | HTTPS publik tanpa IP statis |
| Versi kode | Git + GitHub (`Kakiow/PBL`) | Kolaborasi tim |

### 3.2 Statistik Kode

| Jenis | Berkas | Baris |
| :--- | ---: | ---: |
| PHP | 58 | ±6.386 |
| CSS | 24 | ±6.905 |
| JavaScript | 16 | ±2.662 |
| SQL | 1 | 147 |

Aturan proyek membatasi ~300 baris per berkas; komponen besar dipecah (contoh: CSS transaksi dipecah menjadi `transaksi`, `transaksi-jenis`, `transaksi-fields`, `transaksi-preview`).

### 3.3 Implementasi per Modul

#### A. Sesi, Autentikasi, dan Keamanan Akun
- **Satu pintu sesi** (`includes/sesi.php`): `mulai_sesi()` memasang cookie `HttpOnly`, `SameSite=Lax`, dan `Secure` saat HTTPS sebelum `session_start`.
- **Bootstrap modul** (`includes/auth.php`): sesi + koneksi + helper + guard login + cek stempel password. Setiap modul cukup satu `require_once`.
- **Registrasi:** email divalidasi `filter_var`, password minimal 8 karakter, disimpan dengan `password_hash(..., PASSWORD_DEFAULT)` (Bcrypt).
- **Login:** `password_verify`, `session_regenerate_id(true)` untuk mencegah session fixation, limiter 5 gagal per email + IP dalam 10 menit (`includes/batas_login.php`, tabel `percobaan_login`).
- **Stempel password:** hash dari hash password disimpan di sesi; jika password diganti di satu perangkat, sesi di perangkat lain otomatis gugur (`sesi_stempel_sah()`).
- **Lupa password** (`includes/reset_password.php`): token acak sekali pakai, hanya hash SHA-256 yang disimpan, ada waktu kedaluwarsa, dikirim lewat Brevo.
- **CSRF:** `csrf_field()`/`csrf_valid()` dipakai di 21 halaman yang menerima POST (auth, grup, anggota, tagihan, pembayaran, transaksi, profil).
- **Tombol lihat password:** komponen `includes/sandi_field.php` + `assets/js/password-toggle.js` (masukan Milestone 1).

#### B. Grup
- Kode grup 8 karakter dari abjad tanpa karakter ambigu (I, O, 0, 1), dicek unik ke tabel `grup` (`kode_grup_baru()`); tidak bisa diset manual.
- Pembuat grup otomatis menjadi Admin, dan grup baru mendapat kategori dasar: Iuran Kas, Lain-lain, Kebutuhan Kelas.
- Halaman grup (`grup/index.php`): kartu Grup Aktif, daftar grup lain dengan pencarian, favorit bintang, dan urutan drag-and-drop (disimpan di `localStorage`), serta modal `<dialog>` Buat/Gabung grup.
- Anggota yang bergabung otomatis ditagih untuk tagihan semua-anggota yang tenggatnya belum lewat (`tagihkan_tagihan_berjalan()`).
- **Keluar grup** ditolak bila pengguna anggota terakhir atau Admin satu-satunya. **Hapus grup** (Admin) wajib mengetik nama grup, menghapus data secara cascade, dan menghapus berkas bukti terkait. Grup aktif dipindah otomatis lewat `grup_aktif_berikutnya()`.

#### C. Anggota dan Peran
- Filter tab peran, pencarian nama/email, salin kode undangan.
- Admin mengubah peran lewat dropdown; baris yang berubah ditandai dan muncul bar "Simpan perubahan".
- **Tepat 1 Admin:** mempromosikan Admin baru otomatis menurunkan Admin lama menjadi Anggota; server menolak lebih dari satu Admin baru dalam sekali simpan.

#### D. Tagihan
- Form dua seksi (Informasi tagihan & Sasaran). Sasaran **Semua anggota** (default, termasuk anggota yang bergabung kemudian) atau **Pilih anggota** (checkbox, minimal satu).
- Tenggat memakai datepicker kustom dengan `min` hari ini.
- **Edit:** nominal terkunci bila sudah ada pembayaran Menunggu/Disetujui; tenggat lama yang sudah lewat boleh dipertahankan; sasaran tidak bisa dikurangi.
- **Detail:** status per anggota + kartu Kelola Tagihan ("Tagihkan ke N anggota baru" atau "Tambah sasaran"). Penambahan memakai `ON CONFLICT DO NOTHING` agar status lama tidak tertimpa.
- **Hapus:** hanya POST, ditolak bila ada pembayaran Disetujui; berkas bukti dihapus setelah commit.

#### E. Pembayaran
- Empat kartu metode (Tunai, Transfer, E-Wallet, QRIS): 4 kolom di desktop, 2×2 di ponsel.
- Tunai tidak memerlukan bukti; metode lain wajib unggah bukti dan menampilkan info rekening grup.
- Nominal diambil dari `tagihan.jumlah` (nilai POST diabaikan), dan status dikunci ke Menunggu/Lunas sehingga tidak bisa bayar dobel.
- Validasi bukti (`includes/bukti.php`): ukuran ≤ 5 MB, tipe dibaca dari isi berkas lewat `finfo` (JPG, PNG, PDF), nama acak `random_bytes`.
- Bukti otomatis dihapus 5 hari setelah tenggat: dijalankan maks. sekali sehari saat aplikasi diakses dan lewat cron harian 01.00.

#### F. Verifikasi dan Otomasi Buku Kas
- Tab **Menunggu** (default) dan **Riwayat** dengan transisi geser.
- Pratinjau bukti di modal `<dialog>`. Berkas disalurkan lewat `pembayaran/bukti.php` yang memeriksa sesi, keanggotaan grup, dan hak pengelola/pemilik; akses langsung ke `storage/uploads/` diblokir.
- **Tolak** lewat popover bubble dengan alasan wajib; alasan tampil ke anggota di Dashboard/Tagihan.
- **Setujui** dijalankan di dalam satu transaksi basis data:

```php
$pdo->beginTransaction();
// kunci baris pembayaran & tagihan_anggota (SELECT ... FOR UPDATE OF p, ak)
// tolak jika p.status != 'Menunggu', ak.status == 'Lunas', atau transaksi.id_pembayaran sudah ada
// UPDATE pembayaran SET status = 'Disetujui', diverifikasi_oleh, diverifikasi_pada
// UPDATE tagihan_anggota SET status = 'Lunas'
// INSERT INTO transaksi (... jenis = 'Pemasukan', id_pembayaran = ?)
$pdo->commit();
```

  Kolom `transaksi.id_pembayaran` yang UNIQUE menjadi pengaman terakhir: satu pembayaran tidak mungkin menghasilkan dua pemasukan.

#### G. Transaksi
- Tambah/edit/hapus hanya untuk Admin dan Bendahara (`boleh_kelola_transaksi()`); Anggota read-only.
- Form dengan segmented control jenis, chip nominal dan tanggal cepat, ringkasan live, serta validasi isian di `transaksi/_data.php`.
- Kategori teks bebas (contoh "Acara PSHT"); backend mencari kategori yang sama atau membuatnya (`kategori_id_untuk()`).

#### H. Dashboard
- Kartu saldo kas, total pemasukan, total pengeluaran, dan jumlah anggota dari satu query agregat:

```sql
COALESCE(SUM(jumlah) FILTER (WHERE jenis = 'Pemasukan'), 0)   AS pemasukan,
COALESCE(SUM(jumlah) FILTER (WHERE jenis = 'Pengeluaran'), 0) AS pengeluaran
```

- 5 transaksi terakhir, daftar tagihan saya yang belum lunas (beserta alasan penolakan terakhir), dan jumlah pembayaran menunggu bagi pengelola.
- Badge sidebar: Verifikasi = pembayaran Menunggu (pengelola), Tagihan = tagihan saya yang belum lunas.

#### I. Laporan dan Ekspor
- Filter `mulai`–`selesai` (default awal bulan s.d. hari ini), ringkasan dan tabel detail.
- **PDF:** `window.print()` dengan `assets/css/print.css` (`@page A4 portrait`), markup `.print-report` berisi kop SIMKAS, identitas grup, periode, ringkasan, tabel, dan footer "Dicetak pada … oleh …".
- **XLSX:** `laporan/export_xlsx.php` → `xlsx_laporan()` merakit OOXML satu sheet "Laporan Kas" (kop, ringkasan, tabel detail, nominal numerik berformat Rupiah, freeze pane, fit-to-width), nama berkas `Laporan-Kas-<slug>-<mulai>-sd-<selesai>.xlsx`.
- Kedua ekspor mengikuti filter yang sama dan hak akses `akses_menu()['laporan']`.

#### J. Profil
- Kartu Identitas (avatar, nama, email, tanggal bergabung) dan Kartu Grup Aktif (peran, kode undangan, jumlah grup).
- **Foto profil:** modal crop lingkaran (drag, zoom 1–3×, ekspor canvas 400×400 JPEG), unggah AJAX ke `profil/foto.php` (validasi MIME JPG/PNG/WebP, maks. 5 MB, berkas lama dihapus).
- **Edit nama/password** diawali dialog verifikasi password (limit 5 percobaan/10 menit, `session_regenerate_id`). Izin edit berlaku maks. 15 menit dengan hitung mundur dan otomatis dicabut saat pengguna meninggalkan halaman edit. Draft nama disimpan bila sesi edit habis; password tidak pernah disimpan.

#### K. Landing Page
- `landing.php` untuk pengunjung tanpa sesi, **tanpa query basis data**.
- Section: hero dengan jendela demo tiga peran (tab Admin/Bendahara/Anggota, demo Setujui/Tolak dan Bayar → Menunggu), alur uang 4 tahap, fitur, matriks hak akses per peran, FAQ, dan CTA daftar.
- Data demo sintetis dan diberi label "contoh". Animasi reveal tidak pernah menyembunyikan konten.

### 3.4 Komponen Antarmuka Bersama

| Komponen | Berkas | Fungsi |
| :--- | :--- | :--- |
| Sidebar + rail + drawer | `sidebar.css`, `nav.css`, `rail.css`, `sidebar.js` | Navigasi bergrup (Menu/Kas), ikon SVG, badge, mode rail desktop, drawer ponsel |
| Toast | `toast.css`, `toast.js` | Flash PHP dipindah ke pojok kanan atas, auto-tutup; `window.tampilToast()` |
| Datepicker | `datepicker.css`, `datepicker.js` | Kalender kustom, keyboard, `min`, bottom sheet ≤640px |
| Helper form | `form.js` | Format rupiah, chip, pesan error, counter, loading |
| Tabel responsif | `table.css` | `.table-fancy.table-stack` + `data-label`: tabel jadi kartu di ponsel |
| Konfirmasi | `script.js` | `data-konfirmasi` pada form berbahaya |

### 3.5 Deployment

| Lingkungan | URL | Infrastruktur |
| :--- | :--- | :--- |
| Server utama | [pbl.ibni.me](https://pbl.ibni.me) | Laptop bekas difungsikan sebagai server Linux, dikelola lewat SSH Termius + Tailscale mesh VPN |
| Docker stack (OrbStack) | [pblOrb.ibni.me](https://pblOrb.ibni.me) | `pbl-web` (Ubuntu 24.04, PHP 8.3-FPM + Nginx), `pbl-db` (`postgres:16-alpine`), `pbl-tunnel` (cloudflared) |
| VM cadangan (cold standby) | — | OrbStack Linux machine `PBL`, Nginx + PHP-FPM + PostgreSQL lokal, dimatikan dan siap diaktifkan |

**Pengamanan server:** direktori `/config/`, `/includes/`, `/database/`, `/cron/`, dan dotfiles diblokir (HTTP 403); `storage/` milik `www-data` dengan izin `2775` (setgid); cron harian `cron/bersihkan_bukti.php`; batas unggah PHP lewat `.user.ini` dan `client_max_body_size` Nginx.

**Alur update kode:** edit dan uji di laptop → `git push` → `git pull` di container `pbl-web`.

### 3.6 Tampilan Antarmuka Web

Bagian ini menunjukkan hasil implementasi desain dan pemrograman web SIMKAS. Tangkapan layar diambil langsung dari [pblOrb.ibni.me](https://pblOrb.ibni.me) pada 21 Desember 2026 dengan peramban Chrome, lebar layar desktop 1440 px dan ponsel 390 px. Halaman di dalam aplikasi memakai akun berperan Admin pada grup uji TI-2G yang berisi 3 anggota.

**Prinsip desain yang diterapkan:**
- **Satu sistem visual:** navy sebagai warna utama, latar abu sangat muda, kartu putih dengan garis tipis, dan angka rupiah rata kanan. Hijau hanya untuk uang yang benar-benar masuk (Lunas/Disetujui), merah untuk Ditolak.
- **Tata letak konsisten:** sidebar kiri dengan menu bergrup (Menu dan Kas), badge angka, dan kotak pengguna di bawah; area konten memakai judul halaman, deskripsi singkat, lalu kartu.
- **Tanpa framework:** seluruh tampilan dibangun dengan HTML semantik, CSS modular per komponen (24 berkas), dan JavaScript vanilla (16 berkas).
- **Responsif:** pada lebar ≤ 640 px sidebar menjadi drawer, kartu statistik menjadi dua kolom, tabel menjadi kartu bertumpuk, dan tombol aksi melebar penuh.

#### A. Halaman Publik

Landing page memperkenalkan masalah dan alur SIMKAS, dilengkapi jendela demo interaktif tiga peran dengan data contoh yang diberi label.

![Landing page publik SIMKAS dengan demo interaktif tiga peran](../screenshots/01_landing.png)

Halaman Masuk dan Daftar memakai kartu terpusat yang sederhana, lengkap dengan tombol lihat/sembunyikan password.

![Halaman Masuk](../screenshots/02_login.png)

![Halaman Daftar akun](../screenshots/03_register.png)

#### B. Dashboard dan Grup

Dashboard menampilkan saldo, total pemasukan, total pengeluaran, dan jumlah anggota, ditambah kartu tagihan pribadi, pintasan pekerjaan bendahara, dan lima transaksi terbaru.

![Dashboard grup aktif](../screenshots/04_dashboard.png)

Halaman Grup menyorot grup aktif beserta kode undangan, dan menampilkan grup lain dengan pencarian, favorit, serta tombol Jadikan aktif.

![Halaman Grup](../screenshots/05_grup.png)

Halaman Anggota menyediakan tab filter peran, pencarian nama/email, dan dropdown ubah peran khusus Admin.

![Halaman Anggota dan pengaturan peran](../screenshots/06_anggota.png)

#### C. Tagihan dan Pembayaran

Daftar tagihan menampilkan nominal, tenggat, progres pelunasan, dan status pribadi. Form Buat tagihan dibagi menjadi dua seksi: Informasi tagihan dan Sasaran anggota, dengan chip nominal cepat dan datepicker kustom.

![Daftar tagihan kas](../screenshots/07_tagihan.png)

![Form Buat tagihan](../screenshots/08_tagihan_tambah.png)

Detail tagihan menunjukkan ringkasan, linimasa pembayaran pribadi (Dikirim → Ditolak/Disetujui → Lunas), dan status setiap anggota.

![Detail tagihan dan status anggota](../screenshots/09_tagihan_detail.png)

Form Bayar menampilkan nominal yang terkunci, alasan penolakan sebelumnya, dan empat kartu metode pembayaran.

![Form Bayar tagihan dengan kartu metode pembayaran](../screenshots/10_bayar.png)

#### D. Verifikasi, Transaksi, dan Laporan

Halaman Verifikasi memisahkan tab Menunggu dan Riwayat; tiap baris memuat metode, bukti, dan status berwarna.

![Halaman Verifikasi pembayaran (tab Riwayat)](../screenshots/11_verifikasi.png)

Halaman Transaksi menandai pemasukan yang berasal dari verifikasi, sedangkan form Tambah transaksi memakai segmented control jenis, chip nominal dan tanggal, serta ringkasan live di sisi kanan.

![Daftar transaksi kas](../screenshots/12_transaksi.png)

![Form Tambah transaksi dengan ringkasan live](../screenshots/13_transaksi_tambah.png)

Halaman Laporan menyaring transaksi per periode dan menyediakan tombol Unduh PDF serta Unduh XLSX.

![Laporan kas per periode](../screenshots/14_laporan.png)

#### E. Profil

Profil menampilkan kartu identitas dengan foto, tombol Edit profil & password yang diawali verifikasi, dan kartu grup aktif.

![Halaman Profil](../screenshots/15_profil.png)

#### F. Tampilan Ponsel

Pada lebar 390 px, menu berpindah ke drawer, tabel transaksi berubah menjadi kartu bertumpuk, dan kartu metode bayar tersusun 2 × 2.

![Tampilan ponsel: Dashboard, Transaksi, dan Bayar tagihan](../screenshots/16_mobile_dashboard.png) ![](../screenshots/17_mobile_transaksi.png) ![](../screenshots/18_mobile_bayar.png)

---

## Bab 4. Pengujian dan Evaluasi

### 4.1 Metode

Pengujian fungsional *black-box* di Google Chrome dan Microsoft Edge: jalur normal, batas validasi input, dan pengecekan hak akses (akses URL langsung dengan peran yang tidak berhak).

### 4.2 Kasus Uji

| ID | Skenario | Hasil yang Diharapkan | Status |
| :--- | :--- | :--- | :--- |
| TC-01 | Registrasi email valid + password ≥ 8 karakter | Akun tersimpan dengan hash Bcrypt | Lulus |
| TC-02 | Login dengan kredensial benar | Sesi baru, masuk dashboard | Lulus |
| TC-03 | 5× password salah | Login diblokir sementara + pesan sisa waktu | Lulus |
| TC-04 | Buat grup lewat modal | Kode 8 karakter terbit, pembuat jadi Admin | Lulus |
| TC-05 | Gabung grup dengan kode | Masuk sebagai Anggota | Lulus |
| TC-06 | Admin promosikan anggota jadi Bendahara | Peran berubah, menu kas menyesuaikan | Lulus |
| TC-07 | Tagihan sasaran semua anggota | Baris `tagihan_anggota` untuk semua anggota | Lulus |
| TC-08 | Unggah bukti JPG/PNG ≤ 5 MB | Berkas tersimpan, status Menunggu | Lulus |
| TC-09 | Bendahara menyetujui pembayaran | Lunas + transaksi Pemasukan otomatis | Lulus |
| TC-10 | Bendahara menolak dengan alasan | Status Ditolak, alasan tampil ke anggota | Lulus |
| TC-11 | Catat pengeluaran | Saldo dashboard berkurang | Lulus |
| TC-12 | Filter laporan + ekspor XLSX | Berkas terbuka tanpa peringatan korup | Lulus |
| TC-13 | Anggota membuka URL fitur khusus pengelola | Akses ditolak dan dialihkan | Lulus |
| TC-14 | Filter transaksi per kategori dan tanggal | Hanya data sesuai filter | Tidak diuji (FR-11 belum ada) |

**Hasil:** 13 dari 14 kasus uji lulus; 1 tidak dapat diuji karena fiturnya belum ada.

### 4.3 Keterlacakan Kebutuhan

| Kebutuhan | Kasus Uji | Status |
| :--- | :--- | :--- |
| FR-01 | TC-01, TC-02, TC-03 | Terpenuhi |
| FR-02 | TC-04, TC-05 | Terpenuhi |
| FR-03 | TC-05, TC-06 | Terpenuhi |
| FR-04 | TC-07 | Terpenuhi |
| FR-05 | TC-08, TC-09, TC-10 | Terpenuhi |
| FR-06, FR-07 | TC-08 | Terpenuhi |
| FR-08 | TC-09, TC-10 | Terpenuhi |
| FR-09 | TC-09 | Terpenuhi |
| FR-10, FR-12 | TC-11 | Terpenuhi |
| FR-11 | TC-14 | Belum terpenuhi |
| FR-13 | TC-02, TC-11 | Terpenuhi |
| FR-14, FR-15 | TC-12 | Terpenuhi |
| FR-16 | TC-06, TC-13 | Terpenuhi |

### 4.4 Bug dan Kendala

| ID | Temuan | Tingkat | Status |
| :--- | :--- | :--- | :--- |
| BUG-01 | Halaman Transaksi belum punya filter kategori/tanggal (FR-11) | Sedang | Terbuka |
| BUG-02 | Unggah bukti > 5 MB gagal tanpa pesan jelas | Sedang | Selesai: validasi + pesan ramah di `includes/bukti.php` |
| BUG-03 | Saldo di tab dashboard lama tidak terbarui tanpa refresh | Rendah | Terbuka |
| BUG-04 | Pratinjau bukti potret terpotong di ponsel | Rendah | Selesai: `object-fit: contain` di modal |
| — | Redirect antar-modul dengan path dari root menyebabkan loop 302 | Sedang | Selesai: konvensi path relatif terhadap folder modul |

### 4.5 Tindak Lanjut Masukan Milestone 1

| Masukan | Tindak Lanjut | Status |
| :--- | :--- | :--- |
| Landing page | Landing baru: demo tiga peran, alur 4 tahap, matriks peran, FAQ, CTA | Selesai |
| Show password | Komponen `sandi_field.php` + `password-toggle.js` di auth dan profil | Selesai |
| Upload gambar bukti | Validasi 5 MB, MIME biner, nama acak, pratinjau | Selesai |
| Gambar profil | Crop lingkaran canvas + `profil/foto.php` | Selesai |
| Export Excel | Writer XLSX native `includes/xlsx.php` | Selesai |

### 4.6 Penambahan Setelah Milestone 2

Berdasarkan riwayat Git (20 November – 9 Desember 2026):
- Proteksi CSRF diperluas ke semua form POST dan handler `pembayaran/bukti.php` untuk akses bukti yang aman.
- Redesign sidebar, navigasi, dan mode rail beranimasi; dialog konfirmasi global untuk logout.
- Redesign halaman Grup (spotlight grup aktif + direktori), Anggota (filter & pencarian live), dan Profil (menu popover avatar).
- Transisi geser antar-tab Verifikasi; bar simpan perubahan peran dibuat sticky.

---

## Bab 5. Pengelolaan Proyek

### 5.1 Work Breakdown Structure

| Bagian | Tugas Utama | PIC |
| :--- | :--- | :--- |
| 1. Inisiasi & analisis | Kebutuhan fungsional/non-fungsional, SRS, backlog | Ibni Andarta |
| 2. Desain UI/UX | IA & user flow, wireframe, design system, mockup Figma, usability test | Muhammad Ferdi Afiyanto (usability test: Ibni) |
| 3. Front-end | Inisialisasi repo, slicing, antarmuka auth/dashboard, antarmuka Bendahara & Admin, ekspor | Muhammad Nur Rochman |
| 4. Back-end | Basis data & migrasi, autentikasi & RBAC, logika grup/tagihan, bukti & verifikasi, saldo & ekspor | Oktavian Kusuma Al Ghifari |
| 5. Pengujian & deployment | Uji E2E + keamanan (XSS/SQLi), UAT, konfigurasi server & dokumentasi | Ibni Andarta, Oktavian |

### 5.2 Jadwal dan Jalur Kritis (Jobsheet 10)

Perhitungan CPM manual (forward/backward pass) atas 20 aktivitas WBS (A–T):

| Metrik | Nilai |
| :--- | :--- |
| Rentang proyek | Senin 31 Agustus 2026 – Jumat 18 Desember 2026 |
| Durasi | 80 hari kerja (16 minggu, Senin–Jumat) |
| Aktivitas kritis | 12 dari 20 |
| Jalur kritis | A → C → D → F → G → K → L → N → Q → R → S → T |
| Beban hari-aktivitas | Ibni 25 · Ferdi 18 · Rochman 40 · Oktavian 47 (total 130) |

Berkas: `Jobsheet 10/Jobsheet 10 - Jadwal Proyek SIMKAS.xlsx` (WBS, CPM, network diagram, timeline, RACI), `Jobsheet 10/network-diagram.png`, `Jobsheet 10/Jobsheet 10 - Schedule Notion.csv`, dan Gantt `diagrams/gambar_5_1_gantt_chart.png`.

### 5.3 Milestone

| Checkpoint | Target | Isi | Realisasi |
| :--- | :--- | :--- | :--- |
| CP-1 Proposal | 25 Sep 2026 (M4) | SRS, backlog, ERD, wireframe, prototipe Figma | Selesai |
| CP-2 Milestone 1 | 23 Okt 2026 (M8) | Auth, grup, RBAC, dashboard dasar | Selesai; 5 masukan dosen diterima |
| CP-3 Milestone 2 | 20 Nov 2026 (M12) | Tagihan, bukti, verifikasi, pengeluaran, saldo, ekspor | Sebagian: 15/16 FR; laporan disusun 20 Nov 2026 |
| CP-4 Final | 18 Des 2026 (M16) | Integrasi, audit keamanan, UAT, rilis, dokumentasi | Rilis di dua server; FR-11 dan dokumentasi hasil UAT belum tersedia |

### 5.4 Realisasi Pengerjaan

| Periode | Aktivitas |
| :--- | :--- |
| M1–M2 | Wawancara Formadiksi, proposal |
| M3–M4 | ERD, skema 3NF, wireframe dan prototipe Figma |
| M5–M6 | Autentikasi, limiter login, grup kas |
| M7–M8 | Tagihan fleksibel, form bayar, unggah bukti (commit pertama repo 6 Okt 2026; ekspor Excel dan sasaran anggota 23 Okt) |
| M9–M10 | Verifikasi pembayaran, otomasi buku kas |
| M11–M12 | XLSX native, cetak PDF, 5 masukan M1, foto profil, modal grup, popover tolak (19–21 Nov), deployment OrbStack |
| M13–M14 | Redesign sidebar/grup/anggota/profil, CSRF menyeluruh, handler bukti aman (25–26 Nov) |
| M15–M16 | Laporan Milestone 2, merge `IbniCoba` → `main` (9 Des 2026) |

Repositori berisi 72 commit pada `main`.

### 5.5 Kontribusi Anggota

| Nama | Kontribusi Utama | Porsi |
| :--- | :--- | :---: |
| Ibni Andarta | Manajemen proyek, jadwal CPM, integrasi server Linux/Docker/Cloudflare Tunnel, keamanan sesi, dokumentasi dan laporan | 25% |
| Muhammad Ferdi Afiyanto | UI/UX Figma, design system, CSS responsif, pengujian black-box | 25% |
| Muhammad Nur Rochman | Verifikasi pembayaran, buku kas otomatis, writer XLSX, tampilan cetak PDF | 25% |
| Oktavian Kusuma Al Ghifari | Skema basis data, autentikasi Bcrypt, limiter login, modul grup, unggah bukti | 25% |

### 5.6 Perubahan dan Risiko

| ID | Jenis | Deskripsi | Mitigasi |
| :--- | :--- | :--- | :--- |
| CR-01 | Perubahan | FR-11 ditunda dari M12 ke M14 untuk mendahulukan 5 masukan M1 | Disepakati rapat tim; sampai laporan ini disusun belum dikerjakan |
| CR-02 | Perubahan | `akun_dana` dihapus, kategori jadi teks bebas, rekap jadi rentang tanggal bebas | Menyederhanakan alur bendahara tanpa mengurangi fungsi inti |
| R-01 | Teknis | Bukti transfer buram/miring | Modal pratinjau dan panduan unggah |
| R-02 | Jadwal | Waktu UAT dengan pengurus bentrok jadwal kuliah | UAT dijadwalkan M15 dengan data riil |
| R-03 | Infrastruktur | Server tunggal (laptop bekas) rentan mati listrik/koneksi | Redundansi: server utama + Docker stack + VM cadangan |
| R-04 | Keamanan | `config/mail.local.php` sengaja ikut di-track Git, sehingga API key Brevo asli bisa ikut ter-commit (saat ini hanya berisi placeholder) | API key diisi langsung di server atau via env `BREVO_API_KEY` |

---

## Bab 6. Penutup

### 6.1 Kesimpulan

1. **Rumusan masalah 1 terjawab.** Tagihan, bukti, verifikasi, dan buku kas berada dalam satu basis data. Pembayaran yang disetujui otomatis menjadi transaksi pemasukan dalam satu transaksi atomik, sehingga rekap ulang ke Excel tidak diperlukan.
2. **Rumusan masalah 2 terjawab.** Dashboard menghitung saldo, pemasukan, dan pengeluaran langsung dari data setiap kali dibuka, dan laporan per periode bisa diekspor ke XLSX/PDF.
3. **Rumusan masalah 3 terjawab.** Anggota melihat sendiri status setiap tagihan beserta alasan penolakan.
4. 15 dari 16 kebutuhan fungsional selesai; 13 dari 14 kasus uji lulus. Hak akses ditegakkan di server (guard login, peran per grup, keanggotaan grup, CSRF).
5. Aplikasi berjalan publik di dua alamat HTTPS dengan rencana cadangan.

### 6.2 Keterbatasan

- FR-11 (filter halaman Transaksi) belum ada.
- Dashboard tidak memperbarui saldo otomatis tanpa refresh (BUG-03).
- Belum ada hasil pengukuran performa (target < 3 detik) dan berita acara UAT yang terdokumentasi.
- Belum ada pengujian otomatis (unit/integrasi); pengujian masih manual black-box.
- Verifikasi keabsahan uang tetap manual karena tidak ada integrasi bank/payment gateway.

### 6.3 Saran Pengembangan

1. Tambahkan filter kategori, jenis, dan rentang tanggal di `transaksi/index.php` lewat parameter GET (indeks `idx_transaksi_grup_tanggal` sudah mendukung).
2. Laksanakan UAT bersama pengurus Formadiksi dan dokumentasikan berita acaranya.
3. Ukur performa dengan PageSpeed Insights/GTmetrix dan lampirkan hasilnya.
4. Tambahkan notifikasi pengingat tenggat (email Brevo yang sudah terpasang dapat dipakai ulang).
5. Tambahkan pengujian otomatis untuk alur kritis: verifikasi pembayaran, guard anti-dobel, dan hak akses.
6. Pertimbangkan integrasi payment gateway agar pembayaran non-tunai terverifikasi otomatis.

---

## Lampiran

### Lampiran A. Inventaris Dokumen Proyek (`Dokumen_Project/`)

| Berkas / Folder | Isi |
| :--- | :--- |
| `Proposal PBL.md` | Proposal: latar belakang, wawancara, FR/NFR, rancangan DB awal, mockup, WBS, jadwal |
| `Laporan Milestone 2.md/.docx`, `Laporan_Kemajuan_Milestone_2.pdf/.docx` | Laporan kemajuan Milestone 2 |
| `Laporan_Kontribusi_Individu_SIMKAS_Ibni_Andarta.docx` | Laporan kontribusi individu |
| `Jobsheet 10/` | Jadwal proyek: workbook CPM, lembar hitung manual, CSV Notion, network diagram |
| `diagrams/` | Alur sebelum/sesudah, susunan komponen, ERD, Gantt chart |
| `erd/` | ERD notasi Chen + viewer interaktif |
| `pdm/` | Physical Data Model + viewer |
| `ux-flows/` | Inventaris layar, use case UC-001–UC-008, flow viewer |
| `simkas-pbl_20261030/` | Spesifikasi desain deck presentasi (15 slide, 16:9) |
| `media/` | Video demo Milestone 2 dan audio narasi |
| `Notion.zip` | Ekspor workspace Notion proyek |

### Lampiran B. Peta Berkas Kode

Peta berikut dirender dari halaman HTML (`docs/gambar/peta-berkas-kode.html`) agar struktur folder mudah dibaca.

![Peta berkas kode SIMKAS](../gambar/peta-berkas-kode.png)

### Lampiran C. Tautan

| Deskripsi | Tautan |
| :--- | :--- |
| Repositori | [github.com/Kakiow/PBL](https://github.com/Kakiow/PBL) |
| Aplikasi utama | [pbl.ibni.me](https://pbl.ibni.me) |
| Aplikasi cadangan | [pblOrb.ibni.me](https://pblOrb.ibni.me) |
| User flow (proposal) | [Diagram user flow di Google Drive](https://drive.google.com/file/d/17szjzxqbhuG6cQnjZBBCTMorkI_HMKRl/view) |

### Lampiran D. Cara Menjalankan Lokal

1. Buat database PostgreSQL (mis. `simkas`) dan jalankan `database/01_schema.sql`.
2. Atur koneksi di `config/koneksi.php` atau lewat env `DB_*`.
3. (Opsional) Salin `config/mail.local.example.php` ke `config/mail.local.php` dan isi kredensial Brevo.
4. Aktifkan ekstensi PHP `zip` untuk ekspor XLSX.
5. Jalankan `php -S localhost:8000` dari root proyek, lalu buka `http://localhost:8000`.

### Lampiran E. Deklarasi Penggunaan AI

Asisten AI generatif dipakai sebagai alat bantu penyuntingan bahasa, perapian format Markdown, dan pengecekan konsistensi istilah. Isi laporan ini disusun dari dokumen proyek di `Dokumen_Project/` dan kode di repositori, lalu diperiksa ulang oleh tim terhadap aplikasi yang berjalan.
