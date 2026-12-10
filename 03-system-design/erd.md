# Entity Relationship Diagram

Status: **Draft konseptual — bukan migration final.**

```mermaid
erDiagram
 ROLES ||--o{ USERS : assigns
 USERS ||--o{ ORDERS : creates
 USERS ||--o{ ORDER_STATUS_HISTORIES : changes
 CUSTOMERS ||--o{ ORDERS : places
 ORDERS ||--|{ ORDER_ITEMS : contains
 SERVICES ||--o{ ORDER_ITEMS : selected
 ORDERS ||--o{ PAYMENTS : has
 PAYMENTS ||--o{ PAYMENT_WEBHOOK_LOGS : receives
 ROLES { bigint id PK
 varchar name }
 USERS { bigint id PK
 bigint role_id FK
 varchar name
 varchar email
 varchar password_hash
 boolean is_active }
 CUSTOMERS { bigint id PK
 varchar name
 varchar phone
 text address }
 SERVICES { bigint id PK
 varchar name
 varchar unit
 decimal price
 boolean is_active }
 ORDERS { bigint id PK
 bigint customer_id FK
 bigint created_by FK
 varchar order_number
 decimal total_amount
 varchar laundry_status
 datetime received_at
 datetime completed_at }
 ORDER_ITEMS { bigint id PK
 bigint order_id FK
 bigint service_id FK
 varchar service_name_snapshot
 decimal quantity
 decimal unit_price_snapshot
 decimal subtotal }
 PAYMENTS { bigint id PK
 bigint order_id FK
 varchar method
 varchar provider
 varchar gateway_reference
 decimal amount
 varchar payment_status
 datetime paid_at }
 ORDER_STATUS_HISTORIES { bigint id PK
 bigint order_id FK
 bigint changed_by FK
 varchar old_status
 varchar new_status
 datetime changed_at }
 PAYMENT_WEBHOOK_LOGS { bigint id PK
 bigint payment_id FK
 varchar event_id
 varchar processing_status
 datetime received_at }
```

## Catatan
- Pisahkan status pengerjaan laundry dan status pembayaran.
- Simpan snapshot nama layanan dan harga di item order.
- Gunakan DECIMAL untuk uang dan kuantitas.
- Satu order dapat memiliki beberapa payment record jika DP/pelunasan atau retry disetujui.
- Terapkan unique constraint pada nomor order dan identitas event webhook.
- Kolom/relasi harus ditinjau sebelum migration dibuat.
