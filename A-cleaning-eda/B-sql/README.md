# Analisis SQL E-Commerce Olist

## Data
[Olist (Kaggle)](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce), lisensi CC BY-NC-SA 4.0. Database SQLite, order delivered Januari 2017 sampai Agustus 2018.

## Teknik
JOIN, GROUP BY, HAVING, CTE, dan subquery.

## Hasil dan Interpretasi
1. **Tren bulanan:** order naik dari 750 (Jan 2017) ke puncak 7.288 (Nov 2017). Di 2018 bertahan di kisaran 6.000-7.000 per bulan.
2. **Kategori:** health_beauty penyumbang terbesar, sekitar 9% dari total pendapatan.
3. **Belanja per order:** tertinggi di PB (218 BRL), sedangkan SP hanya 125 BRL meski ordernya terbanyak.
4. **Rating:** order terlambat 2,27, tepat waktu 4,29. Sekitar 6,7% order yang punya review terlambat.
5. **Wilayah terlambat:** MA tertinggi (17,5%), lalu CE (13,8%), dibandingkan SP 4,5% (wilayah dengan minimal 500 order).
6. **Pembayaran:** credit card paling dominan, sekitar 78% dari nilai pembayaran.
7. **Beli ulang:** hanya sekitar 3% pelanggan yang membeli lebih dari sekali.
8. **Harga rata-rata:** kategori computers paling tinggi (sekitar 1.099 BRL).

## Rekomendasi
1. Evaluasi pengiriman ke MA dan CE, termasuk ketepatan estimasi waktunya.
2. Uji program pembelian ulang, misalnya voucher setelah order pertama.

## Bantuan AI
Saya memakai Claude (AI) untuk panduan, query, dan draf README. Saya menjalankan query dan memeriksa hasilnya.
