# Use Case Diagram

Status: **Draft — perlu persetujuan klien.**

```mermaid
flowchart LR
  V[Pengunjung]
  A[Admin]
  P[Petugas]
  G[Midtrans]
  subgraph S[Website Laundry]
    L((Lihat informasi layanan))
    AU((Login / Logout))
    U((Kelola pengguna))
    SV((Kelola layanan dan harga))
    C((Kelola pelanggan))
    T((Buat transaksi))
    ST((Perbarui status laundry))
    PAY((Catat pembayaran))
    Q((Buat dan verifikasi QRIS))
    R((Cetak nota))
    H((Riwayat transaksi))
    RP((Laporan))
  end
  V --> L
  A --> AU
  P --> AU
  A --> U
  A --> SV
  A --> C
  P --> C
  A --> T
  P --> T
  A --> ST
  P --> ST
  A --> PAY
  P --> PAY
  PAY --> Q
  G --> Q
  A --> R
  P --> R
  A --> H
  A --> RP
```

Aktor dan batas akses masih perlu divalidasi bersama klien.
