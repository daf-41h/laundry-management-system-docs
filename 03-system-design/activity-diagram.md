# Activity Diagram

Seluruh alur adalah rancangan awal.

## Login
```mermaid
flowchart TD
 A([Mulai]) --> B[Masukkan username dan password]
 B --> C{Kredensial valid?}
 C -- Tidak --> D[Tampilkan pesan kesalahan] --> B
 C -- Ya --> E{Akun aktif?}
 E -- Tidak --> F[Tolak akses]
 E -- Ya --> G[Periksa peran dan izin]
 G --> H[Tampilkan dashboard]
 H --> I([Selesai])
```

## Transaksi dan pembayaran
```mermaid
flowchart TD
 A([Mulai]) --> B[Cari atau input pelanggan]
 B --> C[Pilih layanan dan kuantitas]
 C --> D[Backend validasi dan hitung total]
 D --> E[Simpan order dan item]
 E --> F[Terbitkan nomor order]
 F --> G[Tampilkan nota penerimaan]
 G --> H{Metode pembayaran?}
 H -- Tunai --> I[Catat pembayaran tunai]
 H -- QRIS --> J[Buat transaksi QRIS via backend]
 J --> K[Tampilkan QR]
 K --> L[Terima dan verifikasi webhook]
 I --> M[Perbarui status pembayaran]
 L --> M
 M --> N([Selesai])
```

## Proses laundry
```mermaid
flowchart TD
 A([Order diterima]) --> B[Menunggu] --> C[Dicuci] --> D[Dikeringkan] --> E[Disetrika] --> F[Siap Diambil] --> G[Sudah Diambil] --> H([Selesai])
```

Aturan transisi status dan pembayaran perlu dikonfirmasi klien.
