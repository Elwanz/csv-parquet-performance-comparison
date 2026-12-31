# Analisis Perbandingan Performa Pemrosesan Data Menggunakan PySpark pada Format CSV dan Parquet

## Deskripsi Proyek

Proyek ini bertujuan untuk menganalisis dan membandingkan performa pemrosesan data berukuran besar menggunakan Apache PySpark dengan format penyimpanan CSV dan Parquet.

Dataset yang digunakan adalah **New York City Taxi Fare Prediction**. Pengujian dilakukan untuk mengetahui perbedaan performa kedua format berdasarkan waktu pemrosesan, ukuran penyimpanan, penggunaan memori, serta proses pembacaan dan pengolahan data.

## Tujuan

1. Membandingkan waktu pemrosesan data pada format CSV dan Parquet.
2. Menganalisis perbedaan ukuran file CSV dan Parquet.
3. Mengamati penggunaan RAM selama pemrosesan data.
4. Menguji performa operasi agregasi dan pembacaan data menggunakan PySpark.
5. Menentukan format penyimpanan yang lebih efisien untuk pemrosesan Big Data berdasarkan hasil pengujian.

## Dataset

Dataset yang digunakan adalah **New York City Taxi Fare Prediction** dari Kaggle.

Sumber dataset:  
https://www.kaggle.com/competitions/new-york-city-taxi-fare-prediction/data

File utama yang digunakan:
- `train.csv`

**Catatan:** Dataset tidak disertakan dalam repository karena ukuran file yang besar. Unduh dataset melalui tautan Kaggle di atas.

## Teknologi dan Library

- Python
- Apache PySpark
- Pandas
- Matplotlib
- Psutil
- Google Colab
- Google Drive

## Struktur Repository

```text
nyc-taxi-pyspark-benchmark/
│
├── notebook/
│   └── nyc_taxi_csv_parquet_benchmark.ipynb
│
├── README.md
│
└── requirements.txt
```

## Metode Pengujian

Pengujian dilakukan melalui beberapa tahapan:

1. Membaca dataset dalam format CSV menggunakan PySpark.
2. Melakukan pemeriksaan dan eksplorasi data.
3. Melakukan operasi transformasi dan agregasi data.
4. Mengonversi dataset CSV menjadi format Parquet.
5. Membandingkan ukuran file CSV dan Parquet.
6. Mengukur waktu pembacaan dan pemrosesan data.
7. Mengamati penggunaan memori selama pengujian.
8. Menyajikan hasil perbandingan dalam bentuk tabel dan grafik.

## Anggota Kelompok

| No. | Nama | NIM |
|---|---|---|
| 1 | Muh. Irwansyah | 241011074 |
| 2 | Fadilah Chairunnisa | 241011091 |
| 3 | Syakila Zhalzhabila | 241011100 |

## Cara Menjalankan

1. Unduh atau clone repository ini.
2. Unduh dataset `train.csv` dari Kaggle.
3. Simpan dataset pada folder Google Drive yang digunakan notebook.
4. Buka notebook menggunakan Google Colab.
5. Jalankan setiap bagian kode secara berurutan.
6. Amati hasil pengujian dan perbandingan CSV dengan Parquet.

## Hasil yang Diharapkan

Melalui proyek ini, diharapkan diperoleh gambaran mengenai perbedaan performa format CSV dan Parquet dalam pemrosesan data berukuran besar menggunakan PySpark, sehingga dapat diketahui kelebihan dan kekurangan masing-masing format berdasarkan hasil eksperimen.
