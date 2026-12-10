# Laundry Management System — Dokumentasi Proyek

> **Status: Draft awal — menunggu validasi dan persetujuan klien.** Repository ini menjadi pusat dokumentasi kebutuhan, rancangan, keputusan, pengujian, dan perubahan sistem.

## Ringkasan
Aplikasi web untuk mendukung operasional laundry: pelanggan, transaksi, proses pengerjaan, pembayaran, nota, dan laporan.

## Teknologi yang direncanakan
| Bagian | Teknologi |
|---|---|
| Backend | Laravel / PHP |
| Frontend | React / JavaScript |
| Database | MySQL |
| QRIS dinamis | Midtrans |
| Konfirmasi pembayaran | Webhook Midtrans di backend |

## Modul utama
- Landing page informasi layanan.
- Login dan hak akses Admin/Petugas.
- Manajemen pelanggan dan layanan/harga.
- Transaksi laundry dan rincian layanan.
- Status pengerjaan serta histori status.
- Pembayaran tunai/QRIS sesuai kebijakan final.
- Nota penerimaan dan bukti pembayaran.
- Riwayat transaksi dan laporan mingguan/bulanan.

## Struktur
- `01-project-overview/` — deskripsi, ruang lingkup, teknologi.
- `02-requirement-analysis/` — kebutuhan dan peran.
- `03-system-design/` — use case, activity diagram, ERD.
- `04-ui-ux-design/` — arahan desain.
- `05-database/` — rancangan database.
- `07-payment-integration/` — integrasi Midtrans.
- `08-testing/` — rencana pengujian.
- `09-deployment/` — checklist deployment.
- `CHANGELOG.md` — catatan perubahan.

## Status proyek
- [x] Draft ruang lingkup dan modul awal
- [x] Draft aktor dan hak akses
- [x] Draft use case, activity, dan ERD
- [x] Draft integrasi Midtrans QRIS
- [ ] Konfirmasi kebutuhan bisnis dari klien
- [ ] Persetujuan UI/UX
- [ ] Finalisasi database dan API
- [ ] Implementasi dan pengujian
- [ ] Deployment dan serah terima

## Hal yang perlu dikonfirmasi
1. Laundry kiloan, satuan, atau keduanya.
2. Pembayaran di awal, akhir, DP, atau fleksibel.
3. Satu outlet atau multi-outlet.
4. Siapa yang memperbarui status pengerjaan.
5. Daftar layanan, satuan, dan harga resmi.
6. Biaya QRIS ditanggung pelanggan atau pihak laundry.
7. Aturan pembatalan dan refund.

## Keamanan
Jangan commit file `.env`, Server Key Midtrans, password, token, kredensial database, data pribadi pelanggan, atau data transaksi nyata. Gunakan data dummy.

Dokumen ini adalah rancangan awal, bukan bukti bahwa fitur sudah diimplementasikan atau disetujui klien.
