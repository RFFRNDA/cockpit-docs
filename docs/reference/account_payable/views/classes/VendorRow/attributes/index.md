# Attributes (VendorRow)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [anomalies](anomalies.md) | `int` | Jumlah anomali terbuka yang dimiliki vendor pada baris ini. |
| [last](last.md) | `VendorReview \| None` | Instance `VendorReview` verifikasi terbaru milik vendor, atau None jika belum pernah diverifikasi. |
| [never_verified](never_verified.md) | - | Properti yang mengembalikan `'never'` bila `last` bernilai None, atau None bila sudah pernah diverifikasi. |
| [open_anomaly](open_anomaly.md) | - | Properti yang mengembalikan `'anomaly'` bila jumlah `anomalies` lebih dari nol, atau None bila tidak ada. |
| [standing](standing.md) | `VendorStanding \| None` | Instance `VendorStanding` yang merangkum status nominal open dan paid milik vendor, atau None jika tidak ada. |
| [vendor](vendor.md) | `Vendor` | Instance `Vendor` yang ditampilkan oleh baris daftar vendor ini. |
