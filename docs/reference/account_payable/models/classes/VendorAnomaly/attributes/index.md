# Attributes (VendorAnomaly)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [closed_in](closed_in.md) | - | Relasi opsional ke `VendorReview` yang menutup anomali, atau null selama anomali masih terbuka. |
| [finding](finding.md) | - | Teks deskripsi temuan anomali vendor yang dicatat Treasury. |
| [objects](objects.md) | - | Manager bawaan `VendorAnomaly` yang menggunakan `VendorAnomalyQuerySet`. |
| [opened_in](opened_in.md) | - | Relasi foreign key ke `VendorReview` saat temuan anomali ini pertama kali dibuka. |
| [vendor](vendor.md) | - | Properti yang mengembalikan `Vendor` pemilik anomali melalui `opened_in.vendor`. |
