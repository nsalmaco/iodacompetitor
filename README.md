# Ioda Sense — Competitor Winning & Losing Content Dashboard

Dashboard analitik interaktif berbasis HTML (single-file) untuk memantau dan membandingkan performa konten Instagram kompetitor **Ioda Academy** di seluruh Akademi IODA.

## ✨ Fitur Utama

- **📊 Overview**
  - Ringkasan KPI: total postingan teranalisis, median *Engagement Rate* (`ER%`), *Top Winning ER%*, dan format konten terbaik (`Carousel`, `Image`, `Video/Reel`).
  - Banner kesimpulan cepat + preview 4 konten *Winning* dan 4 konten *Losing*, disertai grafik performa berdasarkan format dan hari posting (WIB).
- **🏆 Winning & 📉 Losing Content**
  - Kartu konten ringkas dengan hook 2 baris, metrik `ER%`, likes, komentar, views, dan tautan langsung ke postingan Instagram.
  - Klik kartu mana saja untuk membuka **Modal Detail** berisi caption lengkap, hashtag, dan seluruh metrik.
- **⚖️ Perbandingan per Akademi IODA**
  - Membandingkan langsung **1 konten Winning vs 1 konten Losing** pada masing-masing Akademi IODA berdasarkan `ER%`, total engagement, atau likes.
- **💡 Kesimpulan, Rekomendasi Konten & Waktu Terbaik**
  - Klasifikasi otomatis ke **6 Pilar Konten** (*Lead Magnet & Freebies*, *Edukasi Praktis, Tips & Tutorial*, *Karier, Portofolio & Realita Kerja*, *Tren Industri, Berita & Studi Kasus*, *Komunitas, Alumni & Interaksi*, dan *Program Promo, Event & Rekrutmen*).
  - Rekomendasi otomatis **konten yang disarankan** vs **kurang disarankan** beserta contoh hook nyata dari data kompetitor.
  - Grafik median `ER%` per pilar dan per jam posting (WIB), serta tabel **Hari & Jam Posting Terbaik (WIB)** untuk tiap Akademi IODA.
- **📋 Semua Postingan & Filter Dinamis**
  - Pencarian caption/hashtag, filter rentang data (**15 Hari Terakhir** vs **Semua Data**), filter Akademi, kompetitor, jenis (`Direct` / `Indirect`), format konten, serta batas minimal followers (default `>= 1.000` agar akun mikro tidak mendistorsi `ER%`).
  - Mendukung unggah file `.csv` langsung dari browser melalui tombol **Muat CSV Lain**.

## 🚀 Cara Update Dashboard

1. Jalankan scraping & ekspor di `../IodaAca/scrape_competitor_postss.ipynb` (atau jalankan **Cell 7 `comp-dashboard`** / `python build_competitor_dashboard.py`).
2. File `index.html` di folder ini otomatis diperbarui dan siap di-push ke GitHub / deploy ke Netlify / GitHub Pages.
