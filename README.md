# Portofolio — Oktavian Silva Febriana, S.H.

Struktur file dipisah per fungsi:

```
oktavian-portfolio/
├── index.html          → seluruh struktur & konten halaman
├── css/
│   └── style.css        → semua styling (palet Deep Plum + Rose Gold)
├── js/
│   └── script.js        → interaksi (nav mobile, scroll reveal, cursor, smooth scroll)
└── assets/
    ├── profile.png       → foto profil (dari foto yang dikirim)
    └── certificates/     → taruh file sertifikat di sini
```

## Cara membuka
Buka `index.html` langsung di browser, atau jalankan local server:
```
npx serve .
```

## Konten yang MASIH DRAF — tolong ganti dengan data asli
1. **Pengalaman** (`index.html`, bagian `#pengalaman`) — saat ini masih contoh generik (magang LBH & organisasi). Ganti dengan pengalaman nyata.
2. **Kontak** (`index.html`, bagian `#kontak`) — email, LinkedIn, Instagram, dan WhatsApp masih contoh. Ganti dengan data asli.

## Sertifikat — SUDAH TERPASANG
5 sertifikat sudah dikonversi ke gambar dan ditampilkan di bagian `#sertifikat`, lengkap dengan judul & klik-untuk-perbesar (lightbox):
- Score Report BEPT / TOEFL ITP — Brawijaya Language Center (skor 355)
- Pelatihan Legal Drafting — Elevify (43 jam)
- Webinar Konstitusi — Mahkamah Konstitusi RI (bersama Prof. Dr. Mahfud MD.)
- Essay Competition Participant — Agrixplosion, Universitas Sebelas Maret
- Microsoft Office Desktop Application — Trust Training Partners

File gambar ada di `assets/certificates/`. Untuk menambah sertifikat baru: simpan gambarnya di folder itu, lalu tambahkan blok berikut di `index.html` pada `<div class="cert-grid" id="certGrid">`:
```html
<button class="cert-card" data-full="assets/certificates/nama-file.jpg">
  <img src="assets/certificates/nama-file.jpg" alt="Nama Sertifikat">
  <div class="cert-caption">
    <span class="cert-title">Judul Sertifikat</span>
    <span class="cert-meta">Penyelenggara &middot; Tanggal</span>
  </div>
</button>
```

## Konsep desain
- **Palet**: Deep Plum (`#1c0d16`, `#241221`) + Rose Gold (`#cf9c8a`, `#dcb2a3`) + Ivory (`#f6ece4`)
- **Tipografi**: Cormorant Garamond (display/serif, untuk judul & aksen italic) + Jost (body, sans-serif ringan)
- **Motif khas**: setiap bagian dinomori seperti pasal dalam dokumen hukum ("Pasal I — Tentang Saya", dst.), sejalan dengan latar belakang hukum Oktavian — bukan angka generik 01/02/03.
- Elemen interaktif: reveal saat scroll, kursor aksen (desktop), navigasi mobile slide-in.
