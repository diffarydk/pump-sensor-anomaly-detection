# Deteksi Anomali pada Pompa Industri

**Evaluasi Komparatif Isolation Forest, PCA Reconstruction Error, dan XGBoost untuk Deteksi Anomali Pompa Industri**

---

## 1. Gambaran Umum

Pompa industri merupakan salah satu komponen penting dalam berbagai kegiatan operasional industri. Kondisi operasionalnya dapat dipantau melalui pengukuran sensor yang memberikan informasi mengenai perubahan perilaku sistem.

Namun, mendeteksi kondisi operasional abnormal dari data sensor deret waktu (*time series*) memiliki beberapa tantangan, termasuk ketidakseimbangan kelas (*class imbalance*), nilai yang hilang (*missing values*), dan potensi perubahan distribusi data seiring waktu (*distribution drift*).

Proyek ini berfokus pada deteksi anomali pompa industri menggunakan dataset Pump Sensor Data dari Kaggle. Penelitian ini membandingkan pendekatan *unsupervised learning* dan *supervised learning* untuk mengidentifikasi apakah suatu observasi pompa termasuk kondisi **NORMAL** atau **ABNORMAL**.

Tiga pendekatan yang dibandingkan adalah:

- **Isolation Forest:** Algoritma unsupervised untuk mendeteksi observasi yang menyimpang dari pola mayoritas.
- **PCA Reconstruction Error:** Pendekatan unsupervised yang mendeteksi anomali berdasarkan besarnya kesalahan rekonstruksi data.
- **XGBoost:** Algoritma supervised yang digunakan sebagai pembanding klasifikasi.

Eksperimen juga mengevaluasi kontribusi fitur statistik *rolling* serta performa model pada data yang dibagi berdasarkan urutan waktu.

## 2. Tujuan Penelitian

Tujuan utama proyek ini adalah:

1. Mengevaluasi performa pendekatan unsupervised dan supervised dalam mendeteksi anomali pada pompa industri.
2. Membandingkan Isolation Forest, PCA Reconstruction Error, dan XGBoost dalam mengidentifikasi kondisi operasional NORMAL dan ABNORMAL.
3. Menginvestigasi kontribusi fitur statistik rolling terhadap performa deteksi anomali.
4. Mengevaluasi kemampuan generalisasi model pada data yang dipisahkan berdasarkan urutan waktu.
5. Menginvestigasi potensi pengaruh artefak data terhadap hasil deteksi anomali.

## 3. Dataset

### Sumber Data

Dataset yang digunakan dalam penelitian ini adalah **Pump Sensor Data**, yang tersedia secara publik melalui Kaggle.

- Sumber: [Pump Sensor Data – Kaggle](https://www.kaggle.com/datasets/nphantawee/pump-sensor-data)
- File: `sensor.csv`
- Jenis data: Data sensor industri berbentuk deret waktu (*time series*).

### Label Asli

Dataset memiliki tiga label kondisi operasional:

| Label | Keterangan |
|---|---|
| NORMAL | Kondisi operasional normal |
| BROKEN | Kondisi pompa mengalami kerusakan |
| RECOVERING | Kondisi pompa dalam proses pemulihan |

### Transformasi Target

Dalam penelitian ini, label asli ditransformasikan menjadi dua kelas:

| Label Asli | Label Target |
|---|---|
| NORMAL | NORMAL |
| BROKEN | ABNORMAL |
| RECOVERING | ABNORMAL |

Transformasi ini dilakukan karena fokus penelitian adalah membedakan kondisi operasional normal dan non-normal, bukan mengidentifikasi tahapan kerusakan secara terpisah.

### Informasi Dataset

- Jumlah observasi: Akan dilengkapi berdasarkan hasil eksplorasi data.
- Rentang waktu: Akan dilengkapi berdasarkan hasil eksplorasi data.
- Jumlah fitur sensor: Akan dilengkapi berdasarkan hasil eksplorasi data.
- Distribusi kelas: Akan dilengkapi berdasarkan hasil transformasi target.

## 4. Metodologi

Penelitian mengikuti alur kerja machine learning yang mencakup eksplorasi data, preprocessing, feature engineering, pengembangan model, dan evaluasi.

### 4.1 Preprocessing Data

Tahapan preprocessing mempertimbangkan beberapa hal berikut:

- Menangani nilai sensor yang hilang (*missing values*).
- Menggunakan *causal forward-fill* jika sesuai.
- Mencegah penggunaan informasi dari observasi masa depan untuk memproses observasi masa lalu.
- Melakukan fitting transformasi preprocessing hanya menggunakan data training.

### 4.2 Feature Engineering

Eksperimen mengevaluasi dua konfigurasi fitur:

- **Raw Features:** Menggunakan pengukuran sensor asli.
- **Raw + Rolling Statistical Features:** Menggabungkan pengukuran sensor asli dengan fitur statistik yang dihitung menggunakan jendela waktu bergulir.

Jendela waktu utama yang digunakan adalah 15 menit, sedangkan jendela 60 menit direncanakan sebagai eksperimen sensitivitas.

### 4.3 Pembagian Data

Pembagian data dilakukan secara kronologis untuk mempertahankan urutan waktu dan mengevaluasi performa model pada observasi dari periode berikutnya.

| Data | Proporsi | Tujuan |
|---|---:|---|
| Training | 50% | Melatih model |
| Validation | 25% | Memilih konfigurasi dan menentukan threshold |
| Testing | 25% | Evaluasi akhir secara independen |

Data testing tidak digunakan untuk pemilihan model maupun penentuan threshold.

## 5. Model yang Digunakan

Penelitian membandingkan tiga pendekatan machine learning:

| Model | Pendekatan | Peran |
|---|---|---|
| Isolation Forest | Unsupervised | Model utama deteksi anomali |
| PCA Reconstruction Error | Unsupervised | Model pembanding deteksi anomali |
| XGBoost | Supervised | Pembanding klasifikasi |

Detail implementasi dan konfigurasi masing-masing model akan dilengkapi seiring perkembangan eksperimen.

## 6. Metrik Evaluasi

Karena dataset memiliki distribusi kelas yang tidak seimbang, penggunaan accuracy saja tidak cukup untuk mengevaluasi performa deteksi anomali.

Metrik evaluasi yang digunakan meliputi:

- Precision
- Recall
- F1-score
- Macro-F1
- PR-AUC
- Confusion Matrix

Evaluasi operasional juga akan mempertimbangkan jumlah false alarm dan performa deteksi pada tingkat kejadian (*event-level detection*), jika implementasinya memungkinkan.

## 7. Hasil dan Pembahasan

Bagian ini akan berisi hasil eksperimen, perbandingan performa model, dan pembahasan temuan penelitian setelah seluruh eksperimen selesai dilaksanakan.

Hasil dan klaim performa tidak akan dicantumkan sebelum tersedia bukti dari eksperimen aktual.

## 8. Struktur Proyek

Bagian ini akan menjelaskan struktur direktori repository dan fungsi setiap file penting setelah struktur proyek difinalisasi.

## 9. Instalasi dan Penggunaan

Bagian ini akan memuat panduan instalasi, konfigurasi environment, dependensi, serta cara menjalankan eksperimen.

## 10. Batasan Penelitian

Penelitian ini memiliki beberapa batasan:

- Menggunakan satu dataset pompa industri yang tersedia secara publik.
- Berfokus pada klasifikasi kondisi NORMAL dan ABNORMAL.
- Tidak secara langsung melakukan prediksi kerusakan jangka panjang (*long-term failure prediction*).
- Tidak melakukan estimasi *Remaining Useful Life* (RUL).
- Generalisasi terhadap sistem pompa industri lainnya masih memerlukan penelitian lebih lanjut.

Batasan tambahan akan didokumentasikan berdasarkan hasil eksperimen.

## 11. Referensi

1. [Pump Sensor Data – Kaggle](https://www.kaggle.com/datasets/nphantawee/pump-sensor-data)

Referensi paper dan dokumentasi teknis tambahan akan dicantumkan seiring perkembangan penelitian.

## 12. Acknowledgements

Proyek ini dikembangkan sebagai bagian dari tugas besar Open Recruitment Asisten Lab Intelligent System & Machine Learning (i-SMILE). 
