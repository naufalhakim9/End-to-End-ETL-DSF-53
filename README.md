# 🚀 E-Commerce Orders ETL Pipeline

[![Python](https://img.shields.io/badge/Python-3.11+-blue.svg?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![Pandas](https://img.shields.io/badge/Pandas-2.0+-darkblue.svg?style=flat-square&logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![Airflow](https://img.shields.io/badge/Apache_Airflow-2.x-pin.svg?style=flat-square&logo=apache-airflow&logoColor=white)](https://airflow.apache.org/)

Pipeline ETL (Extract, Transform, Load) otomatis yang dirancang untuk membersihkan, memvalidasi, dan mengagregasi data transaksi harian dari platform _e-commerce_.

Proyek ini memastikan bahwa data mentah (_raw data_) yang masuk dari berbagai sumber dikonversi menjadi data siap pakai (_analytics-ready data_) dengan standar kualitas data (DQ) yang ketat.

---

## 🏗️ Arsitektur & Alur Data

Pipeline ini berjalan secara harian (_daily_) dengan alur sebagai berikut:

[Extract] --> Membaca CSV mentah (Orders & Products)
│
[Transform] --> Membersihkan data, imputasi nilai kosong, & standardisasi
│
[Validate] --> Quality Gates (Memastikan data 100% bersih & aman)
│
[Load] --> Menyimpan 'orders_clean.csv' & 'summary_report.csv'

---

## ⚡ Fitur Utama & Aturan Transformasi

- **Pembersihan Data Otomatis:** Menghapus data duplikat dan transaksi anomali (seperti total harga negatif).
- **Imputasi Cerdas:** Mengisi email kosong dengan data _placeholder_ dan melengkapi harga kosong menggunakan nilai median.
- **Standardisasi Teks & Waktu:** Mengubah teks kota ke _Title Case_ dan menyamakan channel penjualan. Kolom tanggal dikonversi ke tipe data `datetime64` yang kebal terhadap variasi _environment_ (cross-platform kompatibel).
- **Rekayasa Fitur:** Ekstraksi otomatis kolom `bulan` dan pembuatan segmentasi `kategori_harga` (kecil, sedang, besar).
- **Sistem Validasi Ketat:** Memiliki mekanisme _data quality checks_ sebelum masuk ke tahap penyimpanan. Jika ada 1 cek yang gagal, pipeline otomatis memicu _retry_ hingga batas maksimal sebelum mengirimkan sinyal _alert_.

---

## 🚀 Cara Menjalankan Secara Lokal

### 1. Prasyarat

Pastikan Anda sudah menginstal Python 3.11+ dan Pandas versi terbaru di komputer Anda.

### 2. Jalankan Pipeline

Gunakan berkas orchestrator utama untuk mengeksekusi seluruh rangkaian ETL:

```bash
python orchestrator.py
```
