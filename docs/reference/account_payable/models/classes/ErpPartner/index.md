# ErpPartner

An ERP `res_partner` that received a payment, with the name and tax number ERP gives it.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.models`
- **Bases:** `models.Model`

```python
class ErpPartner
```

## Remarks

One row per partner, whatever it is: a company, a person of PT PAL, a bank, an agency. What it is lives in a
table of its own that points here, one per kind that has data of ours (`VendorSource` for vendors), so this
table gains no column or nullable foreign key per kind.

The name is kept because pages name the payee of a payment and cannot ask ERP while they draw. This is the
one copy of `res_partner` the app keeps: three columns, only of the partners paid, filled and renamed by the
sync (`services.erp_partner.remember`). `tax_number` is the NPWP as ERP gave it on the last sync, digits only,
empty when ERP gave none that reads as one (`vendor_matching.clean_tax_number`).

## Attributes

| Attribute | Description |
| :--- | :--- |
| [name](attributes/name.md) | - |
| [objects](attributes/objects.md) | - |
| [source_id](attributes/source_id.md) | - |
| [synced_at](attributes/synced_at.md) | - |
| [tax_number](attributes/tax_number.md) | - |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |
