# PriceNegotiation

Price negotiation phase for a specific vendor's bid response.

## Definition

- **Type:** Class
- **Namespace:** `scm.models`
- **Bases:** `models.Model`

```python
class PriceNegotiation
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [bid_response](attributes/bid_response.md) | Relasi OneToOneField ke `VendorBidResponse` yang sedang dinegosiasikan. |
| [counter_unit_price](attributes/counter_unit_price.md) | Harga satuan penawaran balik dari vendor yang bersifat opsional. |
| [created_at](attributes/created_at.md) | Timestamp waktu dimulainya catatan negosiasi harga. |
| [negotiation_log](attributes/negotiation_log.md) | Catatan riwayat komunikasi dan umpan balik selama negosiasi harga. |
| [status](attributes/status.md) | Status negosiasi dengan pilihan `'NEGOTIATING'`, `'AGREED'`, atau `'REJECTED'`. |
| [target_unit_price](attributes/target_unit_price.md) | Harga satuan target yang diajukan pihak yard dalam negosiasi. |
| [updated_at](attributes/updated_at.md) | Timestamp pembaruan terakhir pada catatan negosiasi harga. |

## Methods

| Method | Description |
| :--- | :--- |
| [save](methods/save.md) | Menyimpan negosiasi serta menyinkronkan status kebutuhan proyek menjadi `'NEGOTIATING'` atau otomatis membuat `PriceDeal` saat `'AGREED'`. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |
