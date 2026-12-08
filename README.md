# LAPORAN TUGAS INDIVIDU - PRAKTIKUM DESAIN WEB

## Pengembangan Website Company Profile Medical Center (Bootstrap 5 & Custom CSS)

## Identitas Mahasiswa

| Data | Keterangan |
| ----- | ----- |
| Nama | Satria Mahardika |
| NPM | 4525210068 |
| Kelas | A |
| Program Studi | Teknik Informatika |
| Mata Kuliah | Prak. Desain Web |
| Studi Kasus | Company Profile — Sehat Sentosa Medical Center |

---

## Deskripsi Proyek

Tugas individu ini bertujuan untuk merancang dan membangun sebuah website ***One Page Company Profile*** bagi **Sehat Sentosa Medical Center** menggunakan kerangka kerja **Bootstrap 5** yang dikombinasikan dengan **Custom CSS (`style.css`)** terpisah. Website ini menyajikan profil layanan kesehatan, ringkasan data pasien, dan formulir pendaftaran janji temu dengan tampilan yang responsif pada perangkat desktop maupun seluler (*mobile*).

---

## Ringkasan Pelaksanaan & Evaluasi (150–250 Kata)

Website *one-page company profile* untuk **Sehat Sentosa Medical Center** dikembangkan menggunakan **Bootstrap 5** yang dipadukan dengan file **Custom CSS (`style.css`)** terpisah. Perancangan mencakup *navbar* responsif, *header* sambutan dengan profil pasien, *alert* informasi yang dapat ditutup (*dismissible*), empat kartu statistik, enam kartu layanan medis, *modal* detail layanan dan konfirmasi, formulir pendaftaran janji temu, serta *footer*. Identitas visual dibangun melalui variabel warna `:root` bertema biru gelap, kelas tombol `.btn-brand`, label bagian `.section-label`, dan bayangan lembut pada kartu.

Selama proses pengerjaan, kendala yang ditemukan adalah ukuran asli gambar layanan yang berbeda-beda sehingga tinggi kartu tidak seragam, tampilan bawaan Bootstrap yang kurang mencerminkan identitas pusat kesehatan, serta tata letak yang harus tetap rapi di berbagai ukuran layar. Solusi yang diterapkan adalah menyeragamkan tinggi gambar dengan `height: 180px` dan `object-fit: cover`, memakai `h-100` pada kartu, mengganti warna navbar dan tombol dengan kelas kustom, serta memanfaatkan *grid* responsif Bootstrap (`col-12`, `col-md-6`, `col-lg-4`) sehingga kartu layanan tampil satu kolom di mobile, dua di tablet, dan tiga di desktop.

---

## Spesifikasi & Komponen Website

Website ini mengimplementasikan komponen utama berikut:

1. **Navbar Responsif (`<nav class="navbar ... brand-navbar sticky-top">`):**
   - Menempel di bagian atas saat halaman digulir dan berubah menjadi menu *hamburger* pada layar kecil.
2. **Header Sambutan (`<main id="dashboard">`):**
   - Menampilkan judul sambutan, deskripsi singkat, dan kotak profil pasien terdaftar.
3. **Card Statistik & Layanan (`.dashboard-card`, `#layanan`):**
   - Empat kartu statistik (kunjungan, konsultasi, hasil lab, keanggotaan) dan enam kartu layanan (Poli Umum, Poli Gigi, Laboratorium, Apotek, Medical Check Up, UGD & Darurat).
4. **Alert (`alert-warning alert-dismissible`):**
   - Informasi jam layanan Medical Check Up akhir pekan yang dapat ditutup.
5. **Modal (`#modalDetail`, `#modalKonfirmasi`):**
   - *Pop-up* informasi layanan dan konfirmasi janji temu.
6. **Form Pendaftaran (`#form`):**
   - Input nama, email, pilihan poli (`<select>`), jenis pembayaran (*radio*), keluhan (`<textarea>`), dan *checkbox* persetujuan.
7. **Footer (`<footer class="brand-footer">`):**
   - Keterangan hak cipta Sehat Sentosa Medical Center.
8. **Custom CSS (`css/style.css`):**
   - Variabel warna, gaya navbar, kartu, tombol, form, footer, dan penyesuaian responsif.

---

## Dokumentasi Visual & Screenshot

### 1. Tampilan Utama Website (Desktop)

![Tampilan Desktop Sehat Sentosa](img/Output%20Web.png)

---

### 2. Tampilan Website (Mobile Responsive)

![Tampilan Mobile Sehat Sentosa](img/Output%20Mobile.png)

---

## Implementasi Kode Utama

### 1. Struktur Komponen Utama HTML (`index.html`)

```html
<!-- Alert -->
<div class="alert alert-warning alert-dismissible fade show" role="alert">
  <strong>Informasi:</strong> Layanan Medical Check Up khusus akhir pekan buka mulai pukul 08:00 - 14:00 WIB.
  <button type="button" class="btn-close" data-bs-dismiss="alert" aria-label="Tutup"></button>
</div>

<!-- Tombol pemicu modal konfirmasi -->
<button type="button" class="btn btn-brand" data-bs-toggle="modal" data-bs-target="#modalKonfirmasi">
  Kirim Pendaftaran
</button>
```

### 2. Custom Branding CSS (`style.css`)

```css
:root {
    --brand-primary: #2a394e;
    --brand-primary-dark: #0a58ca;
    --brand-accent: #198754;
    --brand-background: #f8f9fa;
    --brand-radius: 12px;
}

.brand-navbar {
    background-color: var(--brand-primary);
}

.card-img-top {
    height: 180px;
    object-fit: cover;
}
```

---

## Kesimpulan

Pembuatan website *One Page Company Profile* untuk **Sehat Sentosa Medical Center** menggunakan **Bootstrap 5** dan **Custom CSS** telah menghasilkan halaman dengan *navbar* responsif, *alert*, kartu statistik dan layanan, *modal*, formulir pendaftaran, serta *footer* dengan identitas visual yang konsisten. Formulir saat ini masih berupa tampilan antarmuka dan belum memvalidasi maupun mengirim data.
