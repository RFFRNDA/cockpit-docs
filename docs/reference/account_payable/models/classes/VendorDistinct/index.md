# VendorDistinct

Treasury's answer that two vendors whose names read alike are two vendors, so the pair is not offered again.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.models`
- **Bases:** `models.Model`

```python
class VendorDistinct
```

## Remarks

A pair, so a row of its own and not a column of either vendor: `vendor_a` is the lower id, which `pair` puts first,
and one row says it for both sides. The offer itself is read from the names (`services.vendor_lookalikes`) and
stored nowhere. Grouping them instead is `Vendor.group`, which leaves no pair behind: there is one vendor.

The answer "two" does not outlive a tax number the two share: when ERP gives them one, the sync joins them
(`Vendor.absorb`) and the answer goes with the vendor that goes.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [decided_at](attributes/decided_at.md) | Timestamp saat keputusan pemisahan pasangan vendor dicatat. |
| [decided_by](attributes/decided_by.md) | Relasi opsional ke pengguna yang menyatakan kedua vendor bukan entitas yang sama. |
| [objects](attributes/objects.md) | Manager bawaan `VendorDistinct` yang menggunakan `GuardedQuerySet`. |
| [vendor_a](attributes/vendor_a.md) | Relasi foreign key ke `Vendor` dengan ID lebih kecil pada pasangan. |
| [vendor_b](attributes/vendor_b.md) | Relasi foreign key ke `Vendor` dengan ID lebih besar pada pasangan. |

## Methods

| Method | Description |
| :--- | :--- |
| [carry](methods/carry.md) | What was said of `gone`, a vendor about to be absorbed by `keeper`, holds of `keeper` now: the rows that name`gone` go with it, and the pairs they made are made again with `keeper` (not the pair of the two themselves). |
| [mark](methods/mark.md) | `by` says vendors `x` and `y` (ids) are not the same vendor; saying it again changes nothing. |
| [pair](methods/pair.md) | The two vendor ids in the order a row keeps them. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi model `VendorDistinct` untuk constraint pasangan unik serta urutan `vendor_a < vendor_b`. |
