# Attributes (VendorDistinct)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [decided_at](decided_at.md) | - | Timestamp saat keputusan pemisahan pasangan vendor dicatat. |
| [decided_by](decided_by.md) | - | Relasi opsional ke pengguna yang menyatakan kedua vendor bukan entitas yang sama. |
| [objects](objects.md) | - | Manager bawaan `VendorDistinct` yang menggunakan `GuardedQuerySet`. |
| [vendor_a](vendor_a.md) | - | Relasi foreign key ke `Vendor` dengan ID lebih kecil pada pasangan. |
| [vendor_b](vendor_b.md) | - | Relasi foreign key ke `Vendor` dengan ID lebih besar pada pasangan. |
