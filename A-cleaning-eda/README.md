# Cleaning & EDA E-Commerce Olist

## Masalah
Bagaimana pola penjualan dan pengiriman Olist, dan apa kaitannya dengan rating pelanggan?

## Data
[Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce), lisensi CC BY-NC-SA 4.0. Dipakai 7 file CSV.

## Alat
Python (pandas, matplotlib) di Google Colab.

## Cleaning
Tidak ditemukan baris duplikat. Order disaring ke status delivered periode Januari 2017 sampai Agustus 2018, lalu tabel transaksi disesuaikan dengan order tersebut.

| Tabel | Sebelum | Sesudah |
|---|---|---|
| orders | 99.441 | 96.203 |
| items | 112.650 | 109.872 |
| reviews | 99.224 | 96.087 |
| payments | 103.886 | 100.461 |

Kategori produk yang kosong (610 produk) diberi label unknown.

## Insight dari 5 Visualisasi
1. **Pendapatan bulanan:** puncaknya November 2017 (sekitar 988 ribu BRL). Januari-Agustus 2018 naik sekitar 141% dibanding periode sama 2017.
2. **Kategori:** health_beauty tertinggi (sekitar 1,23 juta BRL), disusul watches_gifts dan bed_bath_table.
3. **Wilayah:** SP memiliki order terbanyak (40.399), jauh di atas RJ (12.310) dan MG (11.319).
4. **Rating:** order tepat waktu rata-rata 4,29, order terlambat 2,27.
5. **Lama kirim:** rata-rata sekitar 12 hari, dengan sebagian order jauh lebih lama.

## Rekomendasi
Pantau order yang mendekati batas estimasi dan siapkan stok untuk lonjakan di bulan November.

## Keterbatasan
Data Brasil 2017-2018. Lonjakan November baru terlihat sekali, dan hubungan keterlambatan dengan rating belum membuktikan sebab-akibat.

## Bantuan AI
Saya memakai Claude (AI) untuk panduan, kode, dan draf README. Saya menjalankan kode di Google Colab dan memeriksa hasilnya.
