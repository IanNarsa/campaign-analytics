<div align="center">

# 📊 Campaign Performance Analysis
### Menemukan efek tersembunyi yang mengubah cara alokasi budget kampanye

**500 interaksi dianalisis → $14,659.60 revenue dibedah → 1 insight kontra-intuitif ditemukan**

[![Excel](https://img.shields.io/badge/Tool-Excel%20%2F%20WPS-217346?style=flat-square&logo=microsoft-excel&logoColor=white)](.)
[![PivotTable](https://img.shields.io/badge/Method-PivotTable%20Analysis-2E74B5?style=flat-square)](.)
[![Status](https://img.shields.io/badge/Status-Complete-brightgreen?style=flat-square)](.)

</div>

---



> **"Campaign B lebih baik dari Campaign A"** — kesimpulan ini **salah** untuk separuh audiens.
> Analisis mendalam mengungkap pelanggan **Existing** dan **New** justru merespons kampanye
> dengan arah **berlawanan** — sebuah *crossover effect* yang jika diabaikan bisa membuat tim
> marketing salah alokasi budget hingga jutaan rupiah.

| Metrik | Hasil |
|---|---|
| 🎯 Overall Conversion Rate | **47.8%** |
| 💰 Total Revenue Dianalisis | **$14,659.60** |
| 📈 Korelasi Time-on-Site → Konversi | **0.85** (sangat kuat) |
| 🔍 Insight Kontra-intuitif Ditemukan | **Crossover effect** Customer Type × Campaign |
| 🧮 Pivot Table Dibangun | **9 tabel**, 5 dimensi analisis |

---

## 🖼️ Preview Dashboard

<div align="center">
<img src="assets/dashboard-preview-raw.png" alt="Campaign Performance Dashboard Preview" width="720">

<i>Catatan: ganti gambar ini dengan screenshot dashboard resolusi tinggi langsung dari Excel/WPS sebelum publish (lihat <a href="#-cara-reproduce">Cara Reproduce</a>).</i>
</div>

---

## 🧠 Business Problem

Tim marketing menjalankan 2 tipe kampanye (A & B) di 3 channel (Email, Instagram, Web Banner)
selama satu minggu, menyasar pelanggan Existing maupun New. Pertanyaannya:

- Channel dan campaign mana yang paling efisien?
- Apakah semua segmen pelanggan merespons sama terhadap tiap campaign?
- Sinyal perilaku apa yang bisa memprediksi konversi lebih awal?

## 🔑 Key Findings

1. **Email adalah channel terkuat** — conversion rate 55.1% dan penyumbang 54% dari total revenue.
2. **Time on Site adalah leading indicator yang kuat** — korelasi 0.85 dengan konversi; pengunjung yang konversi bertahan 2.5x lebih lama.
3. **Crossover effect (temuan utama)** — Campaign B unggul 3x lipat untuk pelanggan *Existing*, tapi Campaign A justru lebih baik untuk pelanggan *New*. Rata-rata gabungan menyembunyikan pola ini sepenuhnya.
4. **Tidak ada outlier** pada data Sales maupun Time on Site (divalidasi dengan metode IQR) — data bersih dan siap dianalisis lanjut tanpa cleaning tambahan.

📄 **[Baca laporan lengkap dengan insight & rekomendasi →](report/Campaign_Analysis_Report.pdf)**

## 🛠️ Metodologi & Tools

| Tahap | Tools/Teknik |
|---|---|
| Data cleaning & validasi | Excel/WPS Spreadsheet, metode IQR untuk deteksi outlier |
| Analisis distribusi | `FREQUENCY()` array formula, histogram |
| Analisis korelasi | `CORREL()`, `AVERAGEIF()` |
| Segmentasi multi-dimensi | 9 PivotTable (Channel, Campaign Type, Customer Type, cross-tab) |
| Visualisasi | Dashboard interaktif di Excel/WPS |
| Reporting | Structured insight & recommendation per finding |

## 📁 Struktur Repository

```
campaign-performance-analysis/
├── README.md                              ← kamu di sini
├── data/
│   └── Campaign_Data_Week1.xlsx           ← raw data + pivot tables + dashboard
├── report/
│   └── Campaign_Analysis_Report.pdf       ← executive summary + insight & rekomendasi
└── assets/
    └── dashboard-preview-raw.jpg          ← preview visual dashboard
```

## 🔁 Cara Reproduce

1. Buka `data/Campaign_Data_Week1.xlsx` dengan Excel atau WPS Spreadsheet.
2. Cek sheet `Raw_Data` untuk data mentah (500 baris, 7 kolom).
3. Cek sheet `Pivot_Calc` untuk 9 PivotTable yang jadi dasar seluruh analisis.
4. Cek sheet `Dashboard` untuk ringkasan visual.
5. Bandingkan dengan `report/Campaign_Analysis_Report.pdf` untuk insight & rekomendasi lengkap per temuan.

## 👤 Tentang Analisis Ini

Proyek ini dikerjakan sebagai studi kasus data analyst end-to-end: mulai dari eksplorasi data mentah,
membangun pivot table multi-dimensi, deteksi outlier, hingga menyusun insight bisnis yang *actionable* —
bukan sekadar angka, tapi rekomendasi konkret yang bisa langsung dieksekusi tim marketing.

---

<div align="center">

**📫 Terhubung dengan saya:** [LinkedIn](#) · [Email](#) · [Portfolio Lain](#)

</div>
