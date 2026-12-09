<div align="center">

# 📊 LAPORAN KEMAJUAN *PROJECT-BASED LEARNING* (PBL)
### **MILESTONE 2 — PROGRES REVISI & PEMBARUAN**

**SIMKAS: Sistem Informasi Manajemen Kas dan Keuangan Berbasis Web untuk Kelas dan Organisasi Skala Kecil**

<br/>

[![Milestone](https://img.shields.io/badge/Milestone-2%20(Revisi)-1d4ed8?style=for-the-badge)](https://github.com/Kakiow/PBL)
[![Tim](https://img.shields.io/badge/Tim%207-Kelas%202G%20%C2%B7%20Semester%203-0f766e?style=for-the-badge)](#identitas-tim-penyusun)
[![Tahun Akademik](https://img.shields.io/badge/Tahun%20Akademik-2025%2F2026-4338ca?style=for-the-badge)](#identitas-tim-penyusun)
[![Periode](https://img.shields.io/badge/Periode-Desember%202026-b45309?style=for-the-badge)](#3-penutup)

<br/>

**POLITEKNIK NEGERI MALANG**  
Jurusan Teknologi Informasi · Program Studi Teknik Informatika  
*Desember 2026*

</div>

---

## Identitas Tim Penyusun

| No | Nama Lengkap | NIM |
| :---: | :--- | :---: |
| **1** | Ibni Andarta | `254107020258` |
| **2** | Muhammad Ferdi Afiyanto | `254107020122` |
| **3** | Muhammad Nur Rochman | `254107020121` |
| **4** | Oktavian Kusuma Al Ghifari | `254107020239` |

<details>
<summary><strong>📑 Daftar Isi Navigasi Cepat</strong></summary>

- [1. Progres Revisi](#1-progres-revisi)
- [Peta Cakupan Revisi](#peta-cakupan-revisi)
- [2. Rincian Revisi dan Pembaruan](#2-rincian-revisi-dan-pembaruan)
  - [2.1 Peningkatan Keamanan Aplikasi](#21-peningkatan-keamanan-aplikasi)
  - [2.2 Penyempurnaan Halaman Verifikasi Pembayaran](#22-penyempurnaan-halaman-verifikasi-pembayaran)
  - [2.3 Pembaruan Halaman Tagihan dan Pembayaran](#23-pembaruan-halaman-tagihan-dan-pembayaran)
  - [2.4 Pembaruan Tampilan *Dashboard*](#24-pembaruan-tampilan-dashboard)
  - [2.5 Penyempurnaan Pengelolaan Grup dan Anggota](#25-penyempurnaan-pengelolaan-grup-dan-anggota)
  - [2.6 Pembaruan Profil, Menu Samping, dan Konfirmasi Keluar](#26-pembaruan-profil-menu-samping-dan-konfirmasi-keluar)
- [Ringkasan Dampak per Peran Pengguna](#ringkasan-dampak-per-peran-pengguna)
- [3. Penutup](#3-penutup)

</details>

---

## 1. Progres Revisi

Setelah laporan *Milestone 2* selesai, pengembangan aplikasi **SIMKAS** (*Sistem Informasi Keuangan Kelas*) dilanjutkan. Fokus revisi kali ini ada pada **keamanan**, **kemudahan penggunaan**, dan **tampilan antarmuka**. Perubahan disusun dari kebutuhan pengguna dan hasil evaluasi fitur yang sudah dikembangkan sebelumnya.

> [!NOTE]
> **Cakupan Pembaruan**  
> Perubahannya menyentuh hampir seluruh bagian aplikasi: pengamanan formulir dan akses bukti pembayaran, proses verifikasi, pengelolaan tagihan dan anggota, serta *dashboard* dan navigasi. Dengan perubahan ini, aplikasi diharapkan lebih aman dan lebih mudah dipakai oleh **Admin**, **Bendahara**, maupun **Anggota**.

### Peta Cakupan Revisi

```mermaid
flowchart LR
    R["Revisi Pasca Milestone 2"] --> S["🔒 Keamanan Aplikasi<br/>Proteksi formulir, akses bukti, koneksi DB"]
    R --> V["✅ Verifikasi Pembayaran<br/>Pop-up gambar/PDF, alasan tolak, animasi tab"]
    R --> T["💳 Tagihan & Pembayaran<br/>Kartu metode bayar, form 2 bagian, ringkas sasaran"]
    R --> D["📊 Tampilan Dashboard<br/>Bagian Tagihan Kamu & Perlu Tindakan"]
    R --> G["👥 Grup & Anggota<br/>Highlight grup aktif, favorit, urutkan, filter & sticky save"]
    R --> P["👤 Profil & Navigasi<br/>Identitas/Grup Aktif, foto profil, animasi sidebar, konfirmasi keluar"]
```

---

## 2. Rincian Revisi dan Pembaruan

### 2.1 Peningkatan Keamanan Aplikasi

> [!IMPORTANT]
> Pengamanan diperkuat pada jalur pengiriman formulir, pembatasan akses berkas bukti pembayaran, dan fleksibilitas koneksi basis data.

* **Pengamanan Formulir Menyeluruh:** Kini berlaku di hampir semua proses penting: **masuk**, **pendaftaran**, **pembuatan dan pengubahan grup**, **pengaturan anggota**, **pengelolaan tagihan**, **pembayaran**, **verifikasi**, dan **pencatatan transaksi**. Tujuannya agar data tidak terkirim lewat akses yang seharusnya tidak diizinkan.
* **Pembatasan Akses Bukti Pembayaran:** Bukti hanya bisa dibuka oleh **Admin**, **Bendahara**, dan **anggota yang melakukan pembayaran tersebut**, sehingga anggota lain tidak bisa melihat bukti milik orang lain.
* **Pengaturan Koneksi Database Fleksibel:** Dibuat lebih fleksibel supaya bisa menyesuaikan komputer atau server yang dipakai.

---

### 2.2 Penyempurnaan Halaman Verifikasi Pembayaran

Halaman verifikasi diubah agar pemeriksaan pembayaran lebih praktis:

* **Pratinjau Bukti di Jendela *Pop-up*:** Admin dan Bendahara bisa membuka bukti pembayaran, baik **gambar maupun PDF**, di jendela *pop-up* tanpa harus meninggalkan halaman verifikasi.
* **Kotak Alasan Penolakan:** Kalau pembayaran ditolak, tersedia kotak untuk menuliskan alasan penolakan beserta tombol **batal** dan **tutup**.
* **Animasi Transisi Tab:** Perpindahan antara tab **Menunggu** dan **Riwayat** kini memakai animasi transisi yang lebih halus.

---

### 2.3 Pembaruan Halaman Tagihan dan Pembayaran

* **Kartu Pilihan Metode Pembayaran:** Di halaman anggota, pilihan metode pembayaran tidak lagi berupa *dropdown*, melainkan **kartu pilihan** yang menampilkan ikon dan keterangan untuk empat metode:

| Metode | Penyajian Antarmuka |
| :--- | :--- |
| 💵 **Tunai** | Kartu pilihan dengan ikon dan keterangan |
| 🏦 **Transfer** | Kartu pilihan dengan ikon dan keterangan |
| 📱 **E-Wallet** | Kartu pilihan dengan ikon dan keterangan |
| 📷 **QRIS** | Kartu pilihan dengan ikon dan keterangan |

* **Formulir Tagihan Dua Bagian:** Formulir pembuatan dan pengubahan tagihan dibagi menjadi dua bagian:
  1. **Informasi Tagihan**
  2. **Sasaran Anggota**
* **Tampilan Ringkas untuk Seluruh Anggota:** Saat Admin atau Bendahara memilih opsi menagih seluruh anggota, daftar centang nama anggota disembunyikan agar formulir terlihat lebih ringkas.

---

### 2.4 Pembaruan Tampilan *Dashboard*

*Dashboard* tetap menampilkan ringkasan **saldo**, **pemasukan**, **pengeluaran**, dan **jumlah anggota**, dengan dua tambahan bagian sesuai peran:

| Bagian Baru | Sasaran Peran | Isi & Kegunaan |
| :--- | :--- | :--- |
| **Tagihan Kamu** | Anggota | Memuat sampai **empat tagihan** anggota yang belum lunas beserta tombol untuk **membayar** atau **membayar ulang** kalau pembayaran sebelumnya ditolak. |
| **Perlu Tindakan** | Admin & Bendahara | Berisi **jumlah pembayaran yang menunggu pemeriksaan** dan **akses singkat** ke fitur pembuatan tagihan, pencatatan transaksi, serta laporan. |

---

### 2.5 Penyempurnaan Pengelolaan Grup dan Anggota

* **Halaman Grup:**
  * Grup yang sedang digunakan tampil lebih menonjol, lengkap dengan tombol untuk **menyalin kode undangan** dan fitur **favorit**.
  * Grup lainnya bisa **dicari**, **ditandai sebagai favorit**, dan **diurutkan dengan menggeser posisinya**.
* **Halaman Anggota:**
  * Admin bisa **menyaring data berdasarkan peran**, **mencari nama atau email**, dan melihat **penanda pada baris yang berubah**.
  * Tombol **Simpan Perubahan** dibuat tetap terlihat saat halaman digeser agar penyimpanan lebih mudah dilakukan.

---

### 2.6 Pembaruan Profil, Menu Samping, dan Konfirmasi Keluar

* **Halaman Profil:** Ditata menjadi dua bagian, yaitu **Identitas** dan **Grup Aktif**.
* **Foto Profil:** Tombol kamera pada foto profil kini memberi pilihan untuk **mengubah** atau **menghapus** foto.
* **Menu Samping (*Sidebar*):** Mendapat **animasi** saat ukurannya diperkecil atau diperbesar.
* **Konfirmasi Keluar:** Sebelum pengguna keluar dari akun, aplikasi menampilkan **konfirmasi** agar tidak keluar secara tidak sengaja.

---

## Ringkasan Dampak per Peran Pengguna

| Halaman / Modul | Pembaruan Utama | Admin | Bendahara | Anggota |
| :--- | :--- | :---: | :---: | :---: |
| **Keamanan & Database** | Pengamanan formulir, pembatasan akses bukti, koneksi DB fleksibel | ✅ | ✅ | ✅ |
| **Verifikasi Pembayaran** | *Pop-up* gambar/PDF, kotak alasan tolak (batal & tutup), animasi tab | ✅ | ✅ | ➖ |
| **Tagihan & Pembayaran** | Kartu metode bayar, formulir 2 bagian, sembunyikan daftar saat pilih semua | ✅ | ✅ | ✅ |
| ***Dashboard*** | Bagian *Tagihan Kamu* (maks. 4) & *Perlu Tindakan* | ✅ | ✅ | ✅ |
| **Grup & Anggota** | Highlight grup aktif, favorit, cari, geser urutan, filter peran, penanda ubah & *sticky save* | ✅ | ✅ | ✅ *(Grup)* |
| **Profil & Navigasi** | Profil 2 bagian, ubah/hapus foto, animasi menu samping, konfirmasi keluar | ✅ | ✅ | ✅ |

---

## 3. Penutup

Pembaruan setelah *Milestone 2* berfokus pada keamanan aplikasi dan pengalaman pengguna di hampir semua halaman **SIMKAS**. Perubahan ini diharapkan membuat pengelolaan keuangan kelas lebih tertata dan memudahkan tiap peran menjalankan tugasnya.

> [!TIP]
> **Langkah Berikutnya**  
> Pengujian menyeluruh untuk memastikan fitur yang diperbarui berjalan sesuai kebutuhan.

---

<div align="center">

<sub>**Tim 7 · Kelas 2G · Semester 3 · Tahun Akademik 2025/2026**</sub>  
<sub>Jurusan Teknologi Informasi · Program Studi Teknik Informatika · Politeknik Negeri Malang · Desember 2026</sub>

</div>
