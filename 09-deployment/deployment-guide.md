# Deployment Guide

Status: **Belum final — menunggu pilihan hosting dan konfigurasi produksi.**

## Checklist
- [ ] Domain dan hosting/VPS disetujui klien.
- [ ] HTTPS aktif.
- [ ] Environment production dikonfigurasi aman.
- [ ] Kredensial database dan Midtrans disimpan sebagai secret server.
- [ ] Debug mode dinonaktifkan.
- [ ] Migrasi database ditinjau dan dijalankan.
- [ ] Backup dan prosedur restore diuji.
- [ ] Logging dan monitoring dasar tersedia.
- [ ] URL webhook Midtrans dikonfigurasi dan diuji.
- [ ] Akun Admin awal dibuat dengan aman.
- [ ] UAT dan persetujuan klien selesai.

Jangan commit file .env, dump database berisi data nyata, private key, atau kredensial.
