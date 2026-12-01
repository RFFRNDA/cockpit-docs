# VendorSource

This ERP partner belongs to this vendor.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.models`
- **Bases:** `models.Model`

```python
class VendorSource
```

## Remarks

A vendor holds one of these per partner: ERP often lists one entity as two partners, one for services and one
for goods, and the sync finds the vendor by the partner first (`vendor_matching.resolve_vendor`). A partner
belongs to one vendor only (`partner` is one-to-one). Partners that give the same tax number are the same
entity, so their vendors are one: only the sync keeps them on one vendor, since a CHECK cannot read other rows.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [objects](attributes/objects.md) | Manager bawaan `VendorSource` yang menggunakan `GuardedQuerySet`. |
| [partner](attributes/partner.md) | Relasi one-to-one ke `ErpPartner` yang ditautkan ke vendor. |
| [vendor](attributes/vendor.md) | Relasi foreign key ke `Vendor` pemilik partner ERP terkait. |
