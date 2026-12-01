# PriceDeal

Finalized price and terms agreed between the Yard and the Vendor.

## Definition

- **Type:** Class
- **Namespace:** `scm.models`
- **Bases:** `models.Model`

```python
class PriceDeal
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [approved_at](attributes/approved_at.md) | Timestamp waktu persetujuan kesepakatan harga oleh pihak yard. |
| [approved_by_yard](attributes/approved_by_yard.md) | Penanda boolean apakah kesepakatan harga telah disetujui oleh pihak yard. |
| [deal_date](attributes/deal_date.md) | Tanggal tercapainya kesepakatan harga final antara yard dan vendor. |
| [final_currency](attributes/final_currency.md) | Kode mata uang tiga huruf untuk harga kesepakatan final. |
| [final_unit_price](attributes/final_unit_price.md) | Harga satuan final yang disepakati dengan nilai minimal 0. |
| [negotiation](attributes/negotiation.md) | Relasi OneToOneField ke `PriceNegotiation` yang menghasilkan kesepakatan harga ini. |

## Methods

| Method | Description |
| :--- | :--- |
| [save](methods/save.md) | Menyimpan kesepakatan harga, mengisi `approved_at`, mengubah status kebutuhan menjadi `'DEAL_AGREED'`, serta memilih rute vendor bila disetujui yard. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |
