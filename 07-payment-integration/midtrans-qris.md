# Integrasi Midtrans — QRIS Dinamis

Status: **Rancangan awal; belum ada integrasi produksi.**

## Keputusan sementara
| Aspek | Keputusan |
|---|---|
| Gateway | Midtrans |
| QRIS | Dinamis |
| Pemilik akun gateway | Klien/pemilik laundry |
| Backend | Laravel |
| Frontend | React |
| Database | MySQL |
| Konfirmasi | Webhook Midtrans |
| Biaya transaksi | Belum diputuskan |

## Alur
1. React meminta backend membuat pembayaran untuk order.
2. Laravel mengambil nominal dari database; nominal browser tidak dipercaya.
3. Laravel membuat transaksi ke Midtrans memakai secret di environment server.
4. Backend menyimpan referensi, nominal, status, dan data QR yang diperlukan.
5. React menampilkan QR dan status kepada pelanggan.
6. Midtrans mengirim notifikasi ke endpoint webhook Laravel.
7. Laravel memverifikasi notifikasi, mencocokkan referensi dan nominal, lalu memperbarui status secara idempoten.
8. Jika notifikasi terlambat, backend melakukan rekonsiliasi status melalui API gateway.

## Keamanan
- Server Key tidak pernah dikirim ke frontend.
- Gunakan HTTPS.
- Verifikasi notifikasi sesuai dokumentasi resmi Midtrans.
- Validasi order, nominal, status, dan referensi transaksi.
- Pastikan webhook idempoten.
- Simpan log minimum untuk audit tanpa menyimpan secret.
- Uji sandbox sebelum produksi.

## Keputusan yang masih terbuka
Biaya QRIS, DP/pelunasan, masa berlaku QR, pembatalan, refund, dan prosedur akses akun gateway milik klien.

Referensi: https://docs.midtrans.com/
