# VendorReview

One manual check of a vendor by Treasury: who, when, and what they noted.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.models`
- **Bases:** `models.Model`

```python
class VendorReview
```

## Remarks

Never edited nor deleted, so a vendor's history stays whole. Who opened or
closed an anomaly, and when, is read from here: `VendorAnomaly` keeps no
pair of its own. Made by `Vendor.record_review`.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [note](attributes/note.md) | Catatan verifikasi manual vendor yang diisi petugas Treasury. |
| [reviewed_at](attributes/reviewed_at.md) | Timestamp pencatatan verifikasi vendor. |
| [reviewed_by](attributes/reviewed_by.md) | Relasi foreign key ke pengguna yang melakukan verifikasi vendor. |
| [vendor](attributes/vendor.md) | Relasi foreign key ke `Vendor` yang diverifikasi. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi model `VendorReview` yang mengurutkan riwayat verifikasi dari yang terbaru. |
