# Database Design — Draft

## Entitas awal
roles, users, customers, services, orders, order_items, payments, order_status_histories, payment_webhook_logs.

## Integritas data
- Gunakan primary key dan foreign key.
- Gunakan DECIMAL untuk nominal uang dan kuantitas.
- Simpan snapshot harga/nama layanan pada item transaksi.
- Gunakan transaksi database saat menyimpan order beserta item.
- Terapkan unique constraint pada nomor order dan event webhook.
- Tambahkan indeks sesuai kebutuhan pencarian dan laporan.

## Pertanyaan finalisasi
- Apakah pelanggan walk-in tanpa akun?
- Apakah pembayaran DP/bertahap didukung?
- Apakah ada diskon, pajak, biaya layanan, atau refund?
- Apakah multi-outlet diperlukan?
- Apakah dibutuhkan pickup code dan data pengambil?
