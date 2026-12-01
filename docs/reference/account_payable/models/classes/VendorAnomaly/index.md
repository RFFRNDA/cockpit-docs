# VendorAnomaly

Something Treasury found wrong with a vendor, open until a later review closes it.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.models`
- **Bases:** `models.Model`

```python
class VendorAnomaly
```

## Remarks

The finding is free text: which anomalies matter is what the prototype is
for, so it has no kinds yet. The vendor is the opening review's.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [closed_in](attributes/closed_in.md) | Relasi opsional ke `VendorReview` yang menutup anomali, atau null selama anomali masih terbuka. |
| [finding](attributes/finding.md) | Teks deskripsi temuan anomali vendor yang dicatat Treasury. |
| [objects](attributes/objects.md) | Manager bawaan `VendorAnomaly` yang menggunakan `VendorAnomalyQuerySet`. |
| [opened_in](attributes/opened_in.md) | Relasi foreign key ke `VendorReview` saat temuan anomali ini pertama kali dibuka. |
| [vendor](attributes/vendor.md) | Properti yang mengembalikan `Vendor` pemilik anomali melalui `opened_in.vendor`. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi model `VendorAnomaly` untuk urutan `pk` dan constraint agar `finding` tidak kosong. |
