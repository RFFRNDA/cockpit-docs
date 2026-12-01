# VendorRow

One row of the vendor list: the vendor, what its invoices stand at and what it is flagged for, and its latest verification.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.views`

```python
class VendorRow(vendor: Vendor, anomalies: int, standing: VendorStanding | None, last: VendorReview | None)
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [anomalies](attributes/anomalies.md) | Jumlah anomali terbuka yang dimiliki vendor pada baris ini. |
| [last](attributes/last.md) | Instance `VendorReview` verifikasi terbaru milik vendor, atau None jika belum pernah diverifikasi. |
| [never_verified](attributes/never_verified.md) | Properti yang mengembalikan `'never'` bila `last` bernilai None, atau None bila sudah pernah diverifikasi. |
| [open_anomaly](attributes/open_anomaly.md) | Properti yang mengembalikan `'anomaly'` bila jumlah `anomalies` lebih dari nol, atau None bila tidak ada. |
| [standing](attributes/standing.md) | Instance `VendorStanding` yang merangkum status nominal open dan paid milik vendor, atau None jika tidak ada. |
| [vendor](attributes/vendor.md) | Instance `Vendor` yang ditampilkan oleh baris daftar vendor ini. |
