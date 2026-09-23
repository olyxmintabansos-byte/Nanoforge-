# ⚡ Nanoforge Pro — Growtopia Recycle & Startopia Profit Calculator

<p align="center">
  <img src="https://img.shields.io/badge/Growtopia-Startopia-sky?style=for-the-badge" alt="Growtopia Startopia" />
  <img src="https://img.shields.io/badge/TailwindCSS-v3-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/Deploy-GitHub_Pages-222222?style=for-the-badge&logo=githubpages&logoColor=white" alt="GitHub Pages" />
  <img src="https://img.shields.io/badge/Author-Olyx-10B981?style=for-the-badge&logo=github&logoColor=white" alt="Author" />
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="License" />
</p>

<p align="center">
  🌐 <strong>Live Playable Website:</strong><br>
  👉 <a href="https://olyxmintabansos-byte.github.io/Nanoforge-/" target="_blank"><strong>https://olyxmintabansos-byte.github.io/Nanoforge-/</strong></a>
</p>

---

> **Simulator Daur Ulang Nanoforge & Kalkulator Keuntungan Startopia Growtopia — Hitung Konversi Alat, Produksi Tactical Drone, Teleporter Charge, Pengembalian Alat, Serta Net Profit/Loss (WL & DL) Secara Akurat.**

Menggunakan mesin **Nanoforge** untuk mendaur ulang *Star Tools* berlebih adalah salah satu strategi utama para kapten kapal Startopia untuk memproduksi item bernilai tinggi seperti **Tactical Drone** dan **Teleporter Charge**. **Nanoforge Pro** mensimulasikan mekanisme daur ulang ini secara presisi, memperhitungkan alat yang kembali (*refunded tools*), modal awal, dan laba bersih di setiap siklusnya.

---

## 📑 Daftar Isi

- [Diagram Siklus Daur Ulang](#-diagram-siklus-daur-ulang)
- [Fitur Utama](#-fitur-utama)
- [Mekanisme Matematika Daur Ulang](#-mekanisme-matematika-daur-ulang)
- [Struktur Folder](#-struktur-folder)
- [Cara Menjalankan Secara Lokal](#-cara-menjalankan-secara-lokal)
- [Lisensi & Atribusi](#-lisensi--atribusi)

---

## 🔄 Diagram Siklus Daur Ulang

```mermaid
flowchart LR
    A[20 Star Tools Input] --> B((Nanoforge Chamber))
    B --> C[9 Returned Star Tools]
    B --> D[1x Tactical Drone]
    B --> E[1x Teleporter Charge]
    
    C -. Looping Berantai Sampai Alat Habis .-> A
```

---

## ✨ Fitur Utama

- 🔄 **Dua Mode Perhitungan:**
  - **Single Run:** Menghitung hasil dari 1 siklus peleburan (20 alat $\rightarrow$ 9 alat kembali + 1 Drone + 1 Teleporter).
  - **Full Loop (Until Exhausted):** Mensimulasikan daur ulang rekursif otomatis hingga sisa alat kurang dari 20.
- 💰 **Analisis Finansial & Profitabilitas:**
  - Perhitungan Modal Investasi (*Capital*).
  - Total Omzet Penjualan (*Gross Revenue* dari Drone & Teleporter).
  - Laba/Rugi Bersih (*Net Profit / Loss*) dalam World Lock (WL) dan Diamond Lock (DL).
  - Kalkulasi ROI (*Return on Investment*) dalam persentase.
- 🎛️ **Live Market Tuning:** Sesuaikan rate harga alat kotor, harga Tactical Drone, dan Teleporter Charge dengan kalkulasi otomatis seketika.
- 🎨 **Antarmuka Dark Cyberpunk:** Nuansa futuristik sci-fi biru langit yang dibangun dengan Tailwind CSS dan Lucide Icons.

---

## 🧮 Mekanisme Matematika Daur Ulang

Pada setiap putaran daur ulang Nanoforge:
$$\text{Tools Kembalian} = \left\lfloor \frac{\text{Jumlah Tools}}{20} \right\rfloor \times 9$$
$$\text{Produksi Drone} = \left\lfloor \frac{\text{Jumlah Tools}}{20} \right\rfloor \times 1$$
$$\text{Produksi Teleporter} = \left\lfloor \frac{\text{Jumlah Tools}}{20} \right\rfloor \times 1$$

Total revenue dihitung:
$$\text{Gross Revenue (WL)} = (\text{Total Drone} \times \text{Harga Drone}) + (\text{Total Teleporter} \times \text{Harga Teleporter})$$

---

## 📁 Struktur Folder

```text
Nanoforge-/
├── index.html          # Halaman aplikasi Nanoforge & UI Tailwind
├── script.js           # Engine matematika kalkulasi siklus daur ulang
├── style.css           # Styling kustom & tema cyberpunk
└── README.md           # Dokumentasi resmi
```

---

## 🚀 Cara Menjalankan Secara Lokal

1. **Clone repositori:**
   ```bash
   git clone https://github.com/olyxmintabansos-byte/Nanoforge-.git
   cd Nanoforge-
   ```
2. **Buka di Browser:**
   Buka file `index.html` langsung di browser Anda tanpa perlu server atau setup apa pun.

---

## 📄 Lisensi & Atribusi Hak Cipta

<p align="center">
  <img src="https://img.shields.io/badge/Made%20with%20%E2%9D%A4%EF%B8%8F%20by-Olyx-10B981?style=for-the-badge&logo=github" alt="Made by Olyx" />
  <img src="https://img.shields.io/badge/%C2%A9%202026-Olyx-blue?style=for-the-badge" alt="Copyright 2026 Olyx" />
</p>

<p align="center">
  Crafted with passion & precision by <strong><a href="https://github.com/olyxmintabansos-byte">Olyx</a></strong><br>
  <strong>© 2026 by Olyx (@olyxmintabansos-byte)</strong>. All rights reserved.<br>
  Dilisensikan di bawah naungan <a href="https://opensource.org/licenses/MIT">MIT License</a>.
</p>
