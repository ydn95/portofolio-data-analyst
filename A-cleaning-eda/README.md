# Cleaning & EDA E-Commerce Olist

## Masalah
Bagaimana pola penjualan dan pengiriman Olist, serta kaitannya dengan rating?

## Data
[Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce), lisensi CC BY-NC-SA 4.0.

## Alat
Python (pandas, matplotlib) di Google Colab.

## Langkah Cleaning
- Mengubah format tanggal
- Memakai order berstatus delivered, Januari 2017 sampai Agustus 2018
- Membuang duplikat serta harga atau pembayaran bernilai 0
- Melengkapi terjemahan kategori produk
- Merangkum review dan harga per order

## Insight
- Ada 96.203 order dengan nilai barang sekitar 13,18 juta BRL.
- Rata-rata lama pengiriman sekitar 12 hari.
- Order tepat waktu rata-rata ratingnya sekitar 4,3, order terlambat sekitar 2,3.

## Rekomendasi
Pantau order yang mendekati batas estimasi pengiriman.

## Keterbatasan
Data Brasil periode 2017-2018 dan hanya menunjukkan hubungan, bukan sebab-akibat.

## Bantuan AI
Saya memakai Claude untuk panduan dan kode. Kontribusi saya: [tulis yang benar-benar kamu kerjakan].
