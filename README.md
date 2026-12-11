# Analisis Kepuasan Pelanggan Maskapai Penerbangan (Exploratory Data Analysis)

Proyek analisis data menggunakan Python (Pandas, Matplotlib, Seaborn) untuk mengeksplorasi faktor-faktor yang memengaruhi tingkat kepuasan pelanggan pada dataset relasional **Airlines Customer Satisfaction** (129.880 responden).

![Dashboard Kepuasan Maskapai](dashboard_kepuasan_maskapai_pro.png)

## 1. Key Insights (Temuan Utama)
* **Mayoritas Penumpang Belum Puas:** Dari total 129.880 responden, **56,6%** penumpang berada dalam kategori *neutral or dissatisfied*, sedangkan hanya **43,4%** yang merasa *satisfied*.
* **Ketidakpuasan Terkonsentrasi pada Segmen Spesifik:** Tingkat ketidakpuasan paling tinggi terjadi pada penumpang **Kelas Ekonomi (*Eco*)** dan segmen **Perjalanan Pribadi (*Personal Travel*)**. Sebaliknya, penumpang **Kelas Bisnis (*Business*)** menunjukkan dominasi kepuasan yang sangat tinggi.
* **Penggerak Utama Kepuasan adalah Layanan Digital & Kabin:** Berdasarkan analisis korelasi, faktor yang paling menentukan kepuasan pelanggan secara berturut-turut adalah **`online_boarding`** (~0,50), **`inflight_entertainment`** (~0,40), **`seat_comfort`** (~0,35), dan **`on_board_service`** (~0,32).

## 2. Rekomendasi Strategi Bisnis

| Prioritas | Fokus Permasalahan | Strategi & Langkah Konkret (*Action Plan*) | Target Dampak Bisnis |
| :---: | :--- | :--- | :--- |
| **1** | **Rendahnya kepuasan pada proses *Online Boarding*** (korelasi tertinggi #1) | **Digitalisasi & Penyederhanaan Alur *Check-in*:** Perbarui antarmuka aplikasi *mobile check-in*, sediakan *e-boarding pass* otomatis via WhatsApp/email, dan tambahkan jalur pemindaian mandiri (*self-boarding gate*) untuk kelas Ekonomi. | Meningkatkan skor *rating* `online_boarding` dari skala 2–3 ke 4+ dan mempercepat waktu *boarding*. |
| **2** | **Tingginya ketidakpuasan di Kelas Ekonomi & *Personal Travel*** | **Peningkatan Fasilitas Kabin & Hiburan (*Inflight Experience*):** Perbarui konten hiburan digital (akses *streaming* lokal melalui Wi-Fi kabin) serta evaluasi ergonomis kursi pada armada jarak menengah–jauh. | Menekan angka *neutral or dissatisfied* di segmen Kelas Ekonomi sebesar 10–15%. |
| **3** | **Kesenjangan pengalaman layanan awak kabin (*On-board Service*)** | **Standardisasi Layanan & Manajemen Keterlambatan Proaktif:** Terapkan standar keramahan merata di seluruh kelas kabin, serta sistem notifikasi *delay* otomatis disertai *voucher* minuman/Wi-Fi gratis jika keterlambatan melebihi 45 menit. | Meningkatkan retensi pelanggan non-bisnis dan mengubah pelanggan *disloyal* menjadi pelanggan berulang (*repeat flyers*). |

## 3. Struktur Repositori
* `README.md` — Ringkasan eksekutif, visualisasi utama, *key insights*, dan rekomendasi bisnis.
* `dashboard_kepuasan_maskapai_pro.png` — Visualisasi *dashboard* multi-panel resolusi tinggi (300 DPI).
* `*.ipynb` — File Jupyter Notebook berisi proses penggabungan tabel SQL (`merge`), eksplorasi data, dan kode visualisasi lengkap.
