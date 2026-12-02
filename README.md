# 📊 Exploratory Data Analysis (EDA): Analisis Perilaku Peserta & Evaluasi Kinerja Sistem Ujian Online (CBT)

![Python](https://img.shields.io/badge/Python-3.8%2B-blue?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Preprocessing-F7931E?logo=scikit-learn&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-success)

Repositori ini berisi dokumentasi dan alur kerja *Exploratory Data Analysis* (EDA) untuk menganalisis perilaku peserta ujian serta mengevaluasi kinerja sistem *Computer-Based Test* (CBT). Proyek ini bertujuan untuk memahami faktor-faktor yang memengaruhi kelulusan peserta, mendeteksi anomali atau potensi kecurangan, serta mengoptimalkan beban infrastruktur server ujian.

---

## 👤 Informasi Penulis

* **Nama:** Wahyu Susanto
* **NIM:** 26MA41D003
* **Program Studi:** Magister Ilmu Komputer - Program Pascasarjana
* **Institusi:** Universitas Amikom Purwokerto
* **Tahun:** 2026

---

## 🎯 Latar Belakang & Tujuan Proyek

Implementasi ujian berbasis CBT menawarkan efisiensi dan objektivitas, namun perilaku peserta selama sesi ujian berlangsung sangat berdampak pada skor akhir dan integritas evaluasi. Proyek ini berfokus pada tiga masalah operasional utama:

1. **Prediksi Kelulusan Peserta (`Lulus` vs `Tidak Lulus`):** Mengidentifikasi faktor kunci penyebab kegagalan peserta secara dini.
2. **Deteksi Anomali & Perilaku Berisiko:** Menganalisis indikasi pengerjaan terlalu cepat, kendala koneksi, hingga potensi kecurangan (perpindahan *tab* browser).
3. **Optimasi Infrastruktur Server:** Memetakan beban puncak trafik untuk mencegah *server lag* selama sesi ujian berlangsung.

### Pendekatan Analitis & Target Metrik Pemodelan
| Tipe Pemodelan | Fokus Analisis | Metrik Evaluasi | Target Keberhasilan |
| :--- | :--- | :--- | :--- |
| **Klasifikasi** | Prediksi `status_lulus` ($1$ = Lulus, $0$ = Tidak Lulus) | F1-Score, ROC-AUC | F1-Score $> 0.85$ & AUC $> 0.90$ |
| **Regresi** | Prediksi nilai numerik `skor_akhir` ($0 - 100$) | MAE, RMSE, $R^2$ | MAE $\le 3.5$ poin & $R^2 \ge 0.88$ |
| **Klasterisasi** | Segmentasi gaya pengerjaan peserta (*K-Means*) | Silhouette Score | Silhouette Score $> 0.60$ |

---

## 📁 Deskripsi Dataset

Dataset (`cbt_exam_results.csv`) diekstraksi dari log transaksi basis data internal server CBT, *HTTP logs*, dan Sistem Informasi Akademik, yang terdiri dari **1.000 baris rekaman peserta** dengan **12 variabel utama**:

* `id_peserta`: ID unik peserta ujian (`CBT-XXXX`).
* `nama_peserta`: Nama lengkap peserta.
* `jenis_kelamin`: Jenis kelamin peserta (`L`, `P`, `Laki-laki`, `Wanita`).
* `mata_pelajaran`: Subjek ujian (Matematika, Biologi, dll.).
* `durasi_pengerjaan_menit`: Total waktu sesi ujian dalam menit ($0 - 120$).
* `jumlah_ragu_ragu`: Jumlah soal yang ditandai ragu-ragu.
* `jumlah_pindah_tab`: Frekuensi perpindahan *window/browser tab*.
* `kecepatan_rata_soal_detik`: Rata-rata waktu pengerjaan per butir soal.
* `skor_pra_ujian`: Nilai simulasi / *tryout* sebelum ujian utama ($0 - 100$).
* `skor_akhir`: Nilai akhir ujian CBT utama ($0 - 100$).
* `status_lulus`: Status kelulusan ($1 =$ Lulus jika skor $\ge 75$, $0 =$ Tidak Lulus).
* `waktu_mulai`: *Timestamp* dimulainya sesi ujian (`YYYY-MM-DD HH:MM`).

---

## 🛠️ Alur Kerja Preprocessing & EDA

1. **Data Quality Assessment:**
   * Identifikasi *missing values* pada `skor_pra_ujian` ($4.5\%$) dan `kecepatan_rata_soal_detik` ($1.8\%$).
   * Menemukan inkonsistensi label kategorikal pada `jenis_kelamin` serta *outlier* ekstrem pada durasi pengerjaan ($999$ menit) dan perpindahan *tab* ($> 40$ kali).
2. **Penanganan Missing Values:**
   * **Imputasi Median Berkelompok:** Diterapkan pada `skor_pra_ujian` (mekanisme *MAR*) berdasarkan kelompok `mata_pelajaran`.
   * **KNN Imputer ($k=5$):** Diterapkan pada `kecepatan_rata_soal_detik` (mekanisme *MCAR*).
3. **Transformasi Data & Feature Engineering:**
   * Transformasi logaritma $\log(x+1)$ pada `jumlah_pindah_tab` untuk mengatasi kemiringan distribusi (*right-skewed*).
   * *Scaling* fitur numerik menggunakan `RobustScaler` agar tahan terhadap *outlier*.
   * Standardisasi teks gender dan *One-Hot Encoding* untuk variabel kategorikal.
   * Pembuatan fitur baru: `rasio_waktu_per_nilai` dan `indeks_kecenderungan_curang`.
4. **Penanganan Pencilan (Outliers):**
   * Deteksi menggunakan metode *Interquartile Range* (IQR).
   * Penerapan teknik **Winsorization (Capping)** pada persentil ke-1 dan ke-99 untuk meredam nilai ekstrem tanpa membuang sampel data.

---

## 💡 Temuan Utama (Key Insights)

* **Prediktor Performa Terbaik:** `skor_pra_ujian` memiliki korelasi positif terkuat terhadap `skor_akhir` ($r = +0.72$), menjadikannya indikator paling konsisten untuk memprediksi kelulusan.
* **Dampak Perpindahan Tab Browser:** `jumlah_pindah_tab` memiliki korelasi negatif yang signifikan terhadap `skor_akhir` ($r = -0.48$). Peserta yang berpindah *tab* lebih dari 5 kali mengalami penurunan rata-rata nilai sebesar **18,5 poin**.
* **Rekomendasi Algoritma Machine Learning:**
  * **Random Forest / XGBoost Classifier:** Direkomendasikan untuk menangani interaksi fitur perilaku yang bersifat non-linear.
  * **Logistic Regression (L2 Regularized):** Cocok sebagai *baseline* model dengan interpretabilitas tinggi untuk menyusun skor risiko kelulusan.
  * **Support Vector Machines (SVM - RBF Kernel):** Efektif untuk pemisahan pola non-linear pada data yang memiliki multikolinearitas.

---

## 💻 Teknologi & Library yang Digunakan

* **Bahasa Pemrograman:** Python
* **Manipulasi & Analisis Data:** `pandas`, `numpy`, `scipy`
* **Visualisasi Data:** `matplotlib`, `seaborn`, `missingno`
* **Preprocessing & Imputasi:** `scikit-learn` (`KNNImputer`, `RobustScaler`, `StandardScaler`)

---

## 🚀 Cara Menjalankan Proyek

1. Kloning repositori ini ke komputer lokal Anda:
   ```bash
   git clone https://github.com/username-anda/nama-repositori-cbt-eda.git
   cd nama-repositori-cbt-eda
   ```
2. Instal dependensi yang diperlukan:
   ```bash
   pip install pandas numpy matplotlib seaborn missingno scipy scikit-learn
   ```
3. Pastikan berkas dataset `cbt_exam_results.csv` berada di direktori utama, lalu jalankan skrip atau Jupyter Notebook analisis Anda.
