# Rencana Pengujian

Status: **Belum dijalankan.**

| ID | Skenario | Hasil yang diharapkan |
|---|---|---|
| TC-01 | Login valid | Masuk sesuai peran |
| TC-02 | Login salah | Akses ditolak |
| TC-03 | Petugas membuka fitur Admin | Akses ditolak |
| TC-04 | Membuat transaksi valid | Order dan item tersimpan |
| TC-05 | Total dimanipulasi dari browser | Backend tetap menghitung total benar |
| TC-06 | Memperbarui status | Status dan histori tersimpan |
| TC-07 | Webhook valid | Status pembayaran diperbarui |
| TC-08 | Webhook duplikat | Tidak terjadi pembayaran ganda |
| TC-09 | Signature tidak valid | Tidak mengubah pembayaran |
| TC-10 | Pembayaran kedaluwarsa | Status sesuai aturan gateway |
| TC-11 | Laporan rentang tanggal | Hasil sesuai aturan pendapatan |
| TC-12 | Cetak nota | Detail dan nominal benar |

Catat tanggal, environment, hasil aktual, lulus/gagal, dan bukti uji tanpa data pribadi.
