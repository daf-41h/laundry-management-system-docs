# Kebutuhan Nonfungsional

Status: **Draft — target teknis perlu disepakati**.

- **Keamanan:** autentikasi, otorisasi berbasis peran, validasi input, dan secret hanya di server.
- **Privasi:** kumpulkan data pelanggan seperlunya dan batasi akses.
- **Integritas:** perhitungan nominal dilakukan backend dan perubahan penting dicatat.
- **Keandalan pembayaran:** verifikasi webhook, idempotensi, dan rekonsiliasi status.
- **Kegunaan:** antarmuka responsif untuk desktop dan ponsel.
- **Pemeliharaan:** konfigurasi terpisah dan perubahan terdokumentasi.
- **Backup:** jadwal serta prosedur pemulihan database ditentukan sebelum produksi.
- **Kinerja:** target response time dan kapasitas ditetapkan setelah estimasi beban.

Target uptime, kapasitas, dan retensi log belum ditentukan.
