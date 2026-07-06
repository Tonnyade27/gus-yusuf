# PRD — Website Portofolio & Media Dakwah
## KH. Muhammad Yusuf Chudlori (Gus Yusuf)

**Versi:** 1.0
**Tanggal:** 19 Juni 2026
**Jenis Produk:** Website profil tokoh + portal media/berita (responsif)
**Status:** Draft untuk diskusi & pengembangan

---

## 1. Ringkasan Eksekutif

Website ini dirancang bukan sekadar "portofolio statis", melainkan sebagai **pusat dakwah digital dan media** untuk KH. Muhammad Yusuf Chudlori (Gus Yusuf). Tujuannya menampilkan profil dan kiprah beliau secara utuh — sebagai pengasuh Pondok Pesantren API Tegalrejo, tokoh Nahdlatul Ulama, sekaligus Ketua DPW PKB Jawa Tengah — sambil menjadi kanal resmi penyebaran dakwah yang sejuk dan kultural ke berbagai kalangan, terutama anak muda.

Karena karakter dakwah Gus Yusuf yang adaptif dan aktif di media sosial, website ini diposisikan sebagai **"rumah" konten** yang dapat dibagikan ulang ke seluruh platform (YouTube, Instagram, TikTok, Facebook), sekaligus arsip resmi yang kredibel dan mudah dirujuk media.

---

## 2. Tujuan & Sasaran (Goals)

| Tujuan | Indikator Keberhasilan (KPI) |
|---|---|
| Menjadi sumber informasi resmi & kredibel tentang Gus Yusuf | Muncul di halaman 1 Google untuk pencarian nama beliau |
| Memperluas jangkauan dakwah | Pertumbuhan trafik organik & durasi kunjungan |
| Mengarsipkan konten dakwah secara rapi | Jumlah konten (video, artikel, kajian) terindeks |
| Menjadi kanal berita & agenda terpercaya | Frekuensi update berita & jumlah pembaca |
| Mendukung promosi Pesantren API Tegalrejo | Jumlah pengunjung halaman pesantren / pendaftar |
| Pengalaman optimal di semua perangkat | Skor mobile-friendly & Core Web Vitals "Good" |

---

## 3. Target Pengguna (Personas)

1. **Jamaah / Nahdliyin** — mencari ceramah, jadwal pengajian, dan nasihat keagamaan. Mayoritas akses via **HP**.
2. **Anak muda / santri milenial** — mengikuti konten dakwah ringan, video pendek, kutipan hikmah. Akses via **HP**.
3. **Wali santri / calon santri** — mencari informasi pesantren & pendaftaran. Akses via **HP/laptop**.
4. **Jurnalis / media** — butuh profil resmi, foto resolusi tinggi, rilis berita, kontak. Akses via **laptop**.
5. **Konstituen & relasi politik** — memantau kiprah PKB & kegiatan sosial. Akses via **HP/tablet**.

---

## 4. Lingkup (Scope)

### Termasuk (In-Scope) — MVP
- Halaman publik: Beranda, Profil, Pesantren, Dakwah & Kajian, Berita, Galeri, Agenda, Kontak.
- Modul berita lengkap (kategori, pencarian, share).
- Panel admin (CMS) untuk kelola konten tanpa coding.
- Desain responsif (HP, tablet, laptop) + optimasi SEO.

### Di Luar Lingkup (Out-of-Scope) — Fase Awal
- Transaksi pembayaran online (donasi/PPDB) → masuk Fase 2.
- Aplikasi mobile native (Android/iOS) → opsional, Fase 3.
- Fitur akun member & login publik → Fase 2/3.

---

## 5. Struktur Informasi (Sitemap)

```
Beranda
├── Profil
│   ├── Biografi & Perjalanan
│   ├── Silsilah / Nasab
│   └── Kiprah (NU • PKB • Sosial)
├── Pesantren API Tegalrejo
│   ├── Sejarah (KH. Chudlori – pendiri)
│   ├── Program & Pendidikan
│   └── Info Pendaftaran (PPDB)
├── Dakwah & Kajian
│   ├── Video Ceramah
│   ├── Audio / Podcast
│   ├── Tausiyah & Artikel
│   └── Jadwal Kajian Rutin
├── Berita
│   ├── Headline / Terbaru
│   ├── Kategori (Pesantren • Keagamaan • Politik • Sosial)
│   └── Detail Berita
├── Galeri (Foto • Video)
├── Agenda / Jadwal Kegiatan
├── Karya & Tulisan (opsional)
└── Kontak
```

---

## 6. Detail Fitur per Modul

### 6.1 Beranda (Homepage)
- **Hero section**: foto Gus Yusuf, nama, gelar, tagline singkat (mis. *"Dakwah yang Merangkul"*), tombol CTA ke profil/dakwah.
- **Kutipan hikmah / Quote of the day** yang berganti.
- **3 berita terbaru** (kartu).
- **Video ceramah unggulan** (embed YouTube).
- **Ringkasan profil singkat** + tombol "Selengkapnya".
- **Agenda terdekat** (1–3 jadwal).
- **Sorotan Pesantren API Tegalrejo**.
- **Tautan media sosial** menonjol (Instagram, YouTube, TikTok, Facebook).
- *Opsional widget*: jadwal sholat & tanggal Hijriah berdasarkan lokasi.

### 6.2 Profil
- Biografi naratif (kelahiran, pendidikan, perjalanan dakwah).
- **Silsilah/nasab** sebagai putra almarhum KH. Chudlori.
- **Timeline kiprah**: Pengasuh Pesantren API → Tokoh NU → Ketua DPW PKB Jateng.
- Galeri foto resmi (tersedia versi resolusi tinggi untuk media — "Press Kit").
- Penghargaan / pengakuan (jika ada).

### 6.3 Pesantren API Tegalrejo
- Sejarah pendirian oleh KH. Chudlori.
- Visi, sistem pendidikan salaf, program & kegiatan santri.
- Lokasi + **peta Google Maps** tertanam.
- Galeri kegiatan pesantren.
- Blok **Info Pendaftaran (PPDB)** — Fase 1 informasi statis, Fase 2 formulir online.

### 6.4 Dakwah & Kajian (modul inti)
- **Video Ceramah**: grid embed YouTube, filter tema (akhlak, fiqih, tasawuf, kebangsaan, dll).
- **Audio / Podcast**: pemutar audio untuk rekaman pengajian.
- **Tausiyah & Artikel**: teks nasihat, ringkasan kajian kitab.
- **Jadwal Kajian Rutin**: daftar pengajian berkala (hari, waktu, tempat).
- Tombol share & "salin kutipan" agar mudah disebar ke medsos.

### 6.5 Berita (fitur utama yang diminta) ⭐
Portal berita mini dengan elemen berikut:

**Tampilan daftar:**
- **Headline / berita utama** (banner besar paling atas).
- Daftar berita dengan thumbnail, judul, tanggal, kategori, ringkasan.
- **Filter kategori**: Kegiatan Gus Yusuf • Pesantren • Keagamaan/NU • Politik (PKB Jateng) • Sosial & Kemasyarakatan.
- **Kotak pencarian** berita.
- **Tag** dan **berita populer/terkait**.
- Pagination / infinite scroll.

**Tampilan detail berita:**
- Judul, penulis/sumber, tanggal & waktu, kategori, gambar utama dengan keterangan.
- Isi berita (rich text: heading, kutipan, foto, embed video).
- **Tombol share** (WhatsApp, X/Twitter, Facebook, salin tautan).
- **Berita terkait** di bagian bawah.
- *Opsional*: langganan newsletter / notifikasi.

**Ide tambahan konten berita:**
- Liputan acara & kunjungan beliau.
- Siaran pers / klarifikasi resmi (penting untuk tokoh publik).
- Berita kegiatan pesantren & santri.
- Update kebangsaan/keagamaan dengan perspektif beliau.
- Arsip pemberitaan media tentang Gus Yusuf (kurasi tautan).

### 6.6 Galeri
- Album **Foto** (grid + lightbox).
- Album **Video** (embed).
- Kategori per acara/tahun.

### 6.7 Agenda / Jadwal Kegiatan
- Daftar agenda mendatang (tanggal, acara, lokasi).
- Tampilan list dan/atau kalender.
- Penanda agenda "selesai" otomatis.

### 6.8 Karya & Tulisan (opsional)
- Daftar buku/kitab, makalah, atau kolom yang ditulis beliau.

### 6.9 Kontak
- Formulir kontak (nama, email/WA, pesan).
- Alamat & peta pesantren.
- Kontak narahubung / sekretariat.
- Tautan media sosial resmi.
- **Pemisahan jalur**: undangan ceramah, media/pers, umum.

### 6.10 Panel Admin (CMS)
- Login admin aman.
- CRUD: Berita, Video, Artikel, Agenda, Galeri, Halaman.
- Editor teks kaya (rich text) + unggah gambar.
- Manajemen kategori & tag.
- Multi-peran (Admin & Editor).
- Pratinjau sebelum publish, jadwal publish.

### 6.11 Fitur Pelengkap (nice-to-have)
- Widget **jadwal sholat** & **kalender Hijriah**.
- **Mode gelap (dark mode)**.
- **Donasi/Infaq online** untuk pesantren (Fase 2, payment gateway lokal: Midtrans/Xendit).
- **PPDB online** (Fase 2).
- **PWA** (bisa "diinstal" & akses cepat di HP).

---

## 7. Kebutuhan Non-Fungsional

| Aspek | Standar |
|---|---|
| **Responsif** | Wajib optimal di HP, tablet, laptop/desktop (mobile-first) |
| **Performa** | Core Web Vitals "Good"; muat awal < 3 detik di 4G |
| **SEO** | Meta tag, Open Graph, sitemap.xml, schema.org (Person, NewsArticle, Event) |
| **Aksesibilitas** | Kontras warna baik, alt text gambar, navigasi keyboard |
| **Keamanan** | HTTPS, proteksi form (anti-spam/captcha), backup berkala |
| **Skalabilitas** | Mampu menampung pertumbuhan arsip konten bertahun-tahun |
| **Kompatibilitas** | Chrome, Safari, Firefox, Edge (2 versi terakhir) |
| **Bahasa** | Indonesia (struktur siap multi-bahasa di masa depan) |

---

## 8. Desain & UX (Responsif)

**Pendekatan: Mobile-First.** Mayoritas jamaah mengakses lewat HP, jadi desain dioptimalkan untuk layar kecil lebih dulu, lalu ditingkatkan ke layar besar.

### Breakpoint
| Perangkat | Lebar Layar | Catatan Layout |
|---|---|---|
| **HP (Mobile)** | < 640px | 1 kolom, menu hamburger, tombol besar mudah disentuh |
| **Tablet** | 640px – 1024px | 2 kolom, navigasi sebagian terbuka |
| **Laptop/Desktop** | > 1024px | 3–4 kolom, navigasi penuh, sidebar opsional |

### Arah Desain (Visual)
- **Nuansa**: islami modern, sejuk, bersih — mencerminkan gaya dakwah yang merangkul.
- **Warna**: dominan hijau/teal (nuansa NU & islami) + netral (krem/putih), aksen emas lembut.
- **Tipografi**: font mudah dibaca; opsi font Arab/kaligrafi untuk aksen judul.
- **Komponen**: kartu (card) untuk berita & video, lightbox galeri, tombol share menonjol.
- **Foto**: dominan foto asli beliau berkualitas tinggi sebagai elemen utama.

> Catatan: Sediakan logo & 1–2 referensi visual yang disukai agar arah desain bisa dikunci di awal.

---

## 9. Tech Stack (Rekomendasi)

### Opsi A — **Direkomendasikan** (modern, cepat, SEO kuat)
| Lapisan | Teknologi | Alasan |
|---|---|---|
| **Frontend Framework** | **Next.js 14+ (App Router) + TypeScript** | SEO unggul (SSR/SSG), cepat, ideal untuk portal berita |
| **Styling** | **Tailwind CSS** + **shadcn/ui** | Responsif cepat dibangun, konsisten, mobile-first |
| **CMS (Headless)** | **Payload CMS** atau **Sanity** | Admin ramah non-teknis, fleksibel untuk berita/konten |
| **Database** | **PostgreSQL** (jika Payload) / dataset Sanity | Andal & skalabel |
| **Penyimpanan Media** | **Cloudinary** atau **UploadThing** | Optimasi gambar otomatis (penting untuk kecepatan HP) |
| **Hosting Frontend** | **Vercel** | Integrasi mulus dengan Next.js, CDN global |
| **Hosting CMS/DB** | **Railway / Render / VPS** | Untuk Payload + PostgreSQL |
| **Form & Email** | **Resend** + reCAPTCHA | Notifikasi kontak & anti-spam |
| **Analitik** | **Google Analytics 4** + Vercel Analytics | Pantau trafik & perilaku |

### Opsi B — **Lebih sederhana dikelola** (cocok bila admin awam teknis)
| Lapisan | Teknologi | Alasan |
|---|---|---|
| **Platform** | **WordPress** + tema kustom | Sangat umum di Indonesia, admin familiar, banyak teknisi |
| **Page builder** | Elementor / tema khusus berita | Cepat tanpa coding |
| **Plugin** | Yoast SEO, WP Rocket, formulir kontak | SEO, cache, form siap pakai |
| **Hosting** | Hosting lokal (Niagahoster/Domainesia) | Murah, support lokal |

**Rekomendasi:** Pilih **Opsi A** jika mengutamakan performa, skalabilitas, dan kontrol jangka panjang. Pilih **Opsi B** jika mengutamakan kemudahan kelola harian oleh tim non-teknis dan biaya awal lebih hemat.

---

## 10. Arsitektur (Gambaran Opsi A)

```
[Pengunjung: HP/Tablet/Laptop]
        │  (HTTPS, CDN)
        ▼
[Next.js — Vercel]  ── data ──►  [Headless CMS: Payload/Sanity]
        │                               │
        │                               ▼
   [Cloudinary]                   [PostgreSQL]
   (gambar/video)
        │
        ├──► YouTube (embed video)
        ├──► Google Maps (lokasi pesantren)
        └──► Resend (email form kontak)
```

---

## 11. Roadmap & Fase Pengembangan

### Fase 1 — MVP (Peluncuran)
Beranda, Profil, Pesantren (info), Dakwah & Kajian, **Berita lengkap**, Galeri, Agenda, Kontak, CMS, responsif + SEO dasar.

### Fase 2 — Pengembangan
Donasi/Infaq online, PPDB online (formulir), newsletter, widget jadwal sholat, dark mode, PWA, optimasi SEO lanjutan.

### Fase 3 — Lanjutan (opsional)
Aplikasi mobile, akun member, fitur multi-bahasa, live streaming kajian.

---

## 12. Perkiraan Timeline (estimasi kasar)

| Tahap | Durasi |
|---|---|
| Riset, wireframe & desain UI | 1–2 minggu |
| Setup CMS & struktur data | 1 minggu |
| Pengembangan frontend + integrasi | 3–4 minggu |
| Pengisian konten awal | 1–2 minggu (paralel) |
| Uji coba (QA) lintas perangkat & revisi | 1 minggu |
| Peluncuran | — |
| **Total MVP** | **±7–9 minggu** |

---

## 13. Pemeliharaan & Operasional
- Update konten berita/agenda rutin oleh tim admin.
- Backup database & media berkala (mingguan).
- Pemantauan keamanan & update dependensi.
- Tinjauan performa & SEO tiap bulan.
- Perpanjangan domain & hosting tahunan.

---

## 14. Risiko & Mitigasi

| Risiko | Mitigasi |
|---|---|
| Konten jarang diperbarui | Tunjuk admin/editor khusus + jadwal posting |
| Akurasi data tokoh publik | Validasi biografi & berita ke pihak sekretariat |
| Gambar berat → lambat di HP | Optimasi otomatis via Cloudinary, lazy-load |
| Komentar/spam negatif | Nonaktifkan komentar publik atau moderasi ketat |
| Ketergantungan satu vendor | Dokumentasi & akses akun dipegang internal |

---

## 15. Hal yang Perlu Disiapkan Klien
1. Foto resmi resolusi tinggi (hero, profil, galeri).
2. Materi biografi & silsilah yang sudah divalidasi.
3. Tautan kanal media sosial & channel YouTube resmi.
4. Logo (jika ada) & preferensi warna/visual.
5. Daftar narahubung/sekretariat & alamat pesantren.
6. Akun untuk integrasi (domain, Google, dll).

---

*Dokumen ini adalah draft awal dan dapat disesuaikan setelah diskusi kebutuhan lebih lanjut.*