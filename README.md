# Portofolio Andreas Rio Christian (`anrchrt275`)

Halaman web portofolio dan showcase interaktif milik **Andreas Rio Christian**, mahasiswa Teknologi Informasi (Semester 7) Universitas Darma Persada dengan fokus pada **Web Development**, **Antarmuka Responsif**, serta **Infrastruktur Server & Jaringan**.

**Pratinjau Online:** [portofolio-gamma-six-53.vercel.app](https://portofolio-gamma-six-53.vercel.app/)  
**Curriculum Vitae (PDF):** [Lihat CV di Google Drive](https://drive.google.com/file/d/1KPsnBB0l8sx63VONZc13gNJt0K5tpVL8/view?usp=drive_link)

---

## Ringkasan Karya yang Ditampilkan

Halaman ini dirancang sebagai gerbang pratinjau agar rekruter, HRD, dan rekan teknis dapat meninjau ringkasan karya serta proyek sebelum membuka masing-masing platform secara langsung:

| Bagian | Proyek / Platform | Sorotan Utama | Tautan |
| :--- | :--- | :--- | :--- |
| **01** | **Blog Wisata Nusantara** | Catatan perjalanan destinasi alam Indonesia (Raja Ampat, Pantai Parangtritis, Pantai Senggigi) | [andreas278.blogspot.com](https://andreas278.blogspot.com) |
| **02** | **RiTest Speedtest** | Aplikasi uji kecepatan multi-stream (`PING`, `JITTER`, `DOWNLOAD`, `UPLOAD`) dan matriks latensi server game/DNS (`Live ISP Route`) | [speedtest.bersama.cloud](https://speedtest.bersama.cloud) |
| **03** | **VocaQuill** | Aplikasi web pembelajaran bahasa Inggris pemula (Fonetik, Kosakata, Kata Kerja, Kalimat `S + V + O`, dan Kuis Latihan) | [vocaquill.vercel.app](https://vocaquill.vercel.app/) |
| **04** | **GitHub & Proyek** | `Sentosa Hospital Management System` (PHP), `mobileappscatatuang` (Flutter + PHP API), dan Riset Analisis Sentimen MSCI (Python, Scikit-Learn, TF-IDF, Sastrawi) | [github.com/anrchrt275](https://github.com/anrchrt275/) |
| **05** | **Curriculum Vitae** | Ringkasan profil, domisili, kontak cepat (*Salin Email* dengan notifikasi toast), serta tautan CV lengkap | [Buka CV](https://drive.google.com/file/d/1KPsnBB0l8sx63VONZc13gNJt0K5tpVL8/view?usp=drive_link) |

---

## Keunggulan Teknis & Pengalaman Pengguna (UI/UX)

- **Arsitektur Ringkas Tanpa Dependensi Build**: Seluruh struktur HTML, styling CSS, dan logika JavaScript terkemas rapi dalam satu berkas `index.html` sehingga cepat dimuat dan siap di-deploy langsung di platform statis seperti Vercel.
- **Responsif di Semua Ukuran Layar**:
  - **Desktop (`>= 1024px`)**: Navbar *floating pill* dengan animasi menyusut progresif saat digulir ke bawah.
  - **Mobile (`< 1024px`)**: Tombol tema mengambang di pojok kanan atas dan *bottom tab bar* di bagian bawah yang otomatis bersembunyi saat menyentuh footer.
- **Mode Terang & Mode Gelap (*Light / Dark Mode*)**: Pilihan tema tersimpan di `localStorage` (`porto-theme`), diterapkan sebelum render awal untuk mencegah kedipan, dan seluruh pasangan warna memenuhi rasio kontras WCAG AA.
- **Interaktivitas Fungsional**:
  - **Lightbox Pratinjau Gambar**: Mendukung navigasi `Sebelumnya`/`Berikutnya` dan kontrol keyboard (`Tab`, `Escape`, panah kiri/kanan).
  - **Filter Kategori RiTest**: Penyaringan target rute (`Semua Target`, `Game Populer`, `DNS & Cloud`, `Voice & Media`) beserta tooltip penjelasan metrik.
  - **Salin Email Sekali Klik**: Tombol salin pada kartu CV dengan umpan balik *toast notification* di bagian atas layar.
- **Aksesibilitas & Preferensi Gerak**: Mendukung `prefers-reduced-motion: reduce`, *skip link* untuk pembaca layar, indikator `:focus-visible`, dan area sentuh minimum `44px`.

---

## Struktur Repositori

```text
.
├── index.html          # Halaman portofolio lengkap (HTML, CSS, dan JavaScript inline)
├── README.md           # Dokumentasi proyek
└── gambar/             # Aset tangkapan layar proyek, foto profil, dan favicon
```

---

## Menjalankan Secara Lokal

Karena situs ini sepenuhnya statis tanpa proses build, cukup jalankan server HTTP lokal di direktori proyek:

```bash
python -m http.server 8000
```

Kemudian buka `http://localhost:8000` di browser.

---

## Kontak & Tautan

- **Email:** riochristian36@gmail.com
- **GitHub:** [github.com/anrchrt275](https://github.com/anrchrt275/)
- **Instagram:** [@anrchrt_](https://www.instagram.com/anrchrt_/)
- **YouTube:** [@anrchrt_](https://www.youtube.com/@anrchrt_)
