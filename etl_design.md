# ETL Pipeline Design: E-Commerce Orders

## 1. Overview

Pipeline ini memproses data transaksi e-commerce harian. Proses ini mengambil data mentah, membersihkannya dari anomali (seperti duplikasi dan format yang tidak standar), melakukan rekayasa fitur (menambahkan kategori harga dan bulan), serta menyimpan hasil akhirnya menjadi format yang siap digunakan oleh analis data maupun tim bisnis untuk pelaporan.

## 2. Extract

- **Sumber:** File CSV lokal (direktori `dataset/raw_orders.csv` dan `dataset/raw_products.csv`). Dalam implementasi _real-world_, sumber ini bisa berupa integrasi API, database transaksional, atau _cloud storage_.
- **Format:** Comma-Separated Values (CSV) berisikan data relasional.
- **Volume:** Dataset sampel berskala kecil (130 baris awal untuk tabel pesanan).

## 3. Transform

- **Langkah 1: Menghapus duplikasi baris.**
  - **Kenapa:** Mencegah terjadinya _double-counting_ (perhitungan ganda) pada total pendapatan perusahaan maupun jumlah pesanan pelanggan.
- **Langkah 2: Membuang data anomali (harga negatif).**
  - **Kenapa:** Total harga belanja dengan nilai di bawah nol tidak masuk akal dalam konteks bisnis e-commerce normal dan mengindikasikan adanya _error_ sistem pada saat perekaman data.
- **Langkah 3: Mengisi _missing values_ (Imputasi).**
  - **Kenapa:** Kolom `customer_email` yang kosong diseragamkan dengan _placeholder_ (`unknown@placeholder.com`), sedangkan `total_harga` diisi menggunakan nilai median. Hal ini dilakukan agar agregasi dan analisis tidak gagal (error) akibat nilai _Null/NaN_.
- **Langkah 4: Standardisasi format tanggal.**
  - **Kenapa:** Mengonversi string waktu yang beragam menjadi tipe _datetime_ standar agar validasi lebih mudah dan memungkinkan ekstraksi atribut waktu (seperti hari, bulan, tahun).
- **Langkah 5: Standardisasi nilai teks (Kota dan Channel).**
  - **Kenapa:** Penulisan seperti 'SURABAYA', 'Surabaya', dan 'surabaya' diubah menjadi format _Title Case_ yang rapi. Nama saluran diubah menjadi _lowercase_ dengan _underscore_. Ini sangat penting agar agregasi (_Group By_) berjalan akurat.
- **Langkah 6: Penambahan _Feature Engineering_.**
  - **Kenapa:** Menciptakan kolom baru (`bulan` dan `kategori_harga`) secara otomatis di _backend_ agar tim bisnis bisa langsung melakukan segmentasi pelanggan tanpa perlu membuat formula kalkulasi dari nol.

## 4. Load

- **Tujuan:** Data tersimpan dengan aman untuk analisis lanjutan. Pada tahapan latihan ini, disimulasikan melalui penyimpanan file secara lokal. Pada tingkat produksi (production), data akan dikirim ke _Data Warehouse_ (seperti Google BigQuery atau Snowflake).
- **Format output:** CSV terstruktur yang bersih (`orders_clean.csv`) dan tabel agregasi (_Summary Report_) berskala kategori yang mencakup metrik `total_orders`, `total_revenue`, dan `avg_revenue` (`summary_report.csv`).

## 5. Orchestration

- **Tool:** Apache Airflow
- **Schedule:** _Daily_ (@daily) pada jam 02:00 AM.
  - **Alasan:** Dieksekusi pada dini hari saat _traffic_ transaksi rendah untuk memproses seluruh rekap data hari sebelumnya secara utuh (H-1).
- **DAG flow:**
  `[Extract Data]` ➔ `[Transform Data]` ➔ `[Validate Data]` ➔ `[Load to CSV]`

## 6. Error Handling

- **Skenario 1: Masalah _Encoding_ saat Logging.**
  - **Penanganan:** Jika pipeline gagal mencetak karakter khusus (seperti emoji ✅ atau ❌) di OS Windows, sistem ditangani dengan menyisipkan parameter `encoding='utf-8'` pada penulisan file log, atau mengonversi simbol menjadi _plaintext_ seperti `[PASSED]`/`[FAILED]`.
- \*_Skenario 2: Kegagalan Validasi Data._
  - **Penanganan:** Jika _checkpoint_ pada fase validasi tidak terpenuhi (misalnya masih terdapat duplikat atau kolom tanggal belum bertipe datetime), _task_ akan memberlakukan _retry_ mekanis (maksimal 3 percobaan dengan jeda waktu). Jika gagal berulang, _pipeline status_ menjadi `[FATAL]`, menghentikan tahapan Load, dan mengirim _alert_ kepada Data Engineer.

## 7. Monitoring

- **Bagaimana cara tahu pipeline sukses?**
  Mengecek status indikator warna hijau (Success) di _User Interface_ Airflow pada semua alur DAG harian, serta membaca _output_ pada terminal/file log yang menunjukkan status `[SUCCESS]` di akhir tahapan pipeline.
- **Bagaimana cara tahu data berkualitas?**
  Sistem memiliki satu blok khusus untuk **Validasi** sebelum tahapan Load beroperasi. Ada 5 pemeriksaan ketat yang diterapkan (Toleransi 0 Duplikat, 0 Missing Value, 0 Harga Negatif, konsistensi tipe datetime, dan maksimum 3 variasi _Channel_). Data dipastikan bersih ketika log menampilkan keterangan `"SEMUA LOLOS"`.
