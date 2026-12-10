# Technology Stack

| Layer | Rencana | Tanggung jawab |
|---|---|---|
| Backend | Laravel / PHP | API, autentikasi, aturan bisnis, integrasi gateway |
| Frontend | React / JavaScript | Antarmuka publik dan dashboard |
| Database | MySQL | Penyimpanan data aplikasi |
| Payment gateway | Midtrans | Pembayaran QRIS dinamis |
| Notification | Webhook | Konfirmasi pembayaran ke Laravel |

## Prinsip arsitektur
- React berkomunikasi dengan Laravel melalui API.
- Laravel menjadi sumber kebenaran untuk harga, total tagihan, dan status.
- Kredensial Midtrans hanya disimpan di environment backend.
- Versi framework dan dependensi dicatat saat implementasi dimulai.
