# VendorPriceHistory

Log of unit price changes over time for a specific component-vendor mapping.

## Definition

- **Type:** Class
- **Namespace:** `scm.models`
- **Bases:** `models.Model`

```python
class VendorPriceHistory
```

## Remarks

Append-only and the only place a matrix price is kept. Several rows may
share a date; the one written last is the price of that date.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [created_at](attributes/created_at.md) | Timestamp waktu pencatatan baris riwayat harga vendor. |
| [currency](attributes/currency.md) | Kode mata uang tiga huruf untuk harga satuan historis ini. |
| [effective_date](attributes/effective_date.md) | Tanggal mulai berlakunya harga satuan pada baris riwayat. |
| [matrix](attributes/matrix.md) | Relasi ForeignKey ke `VendorCandidateMatrix` pemilik riwayat harga ini. |
| [unit_price](attributes/unit_price.md) | Nilai harga satuan pada tanggal efektif tertentu dengan batas minimal 0. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |
