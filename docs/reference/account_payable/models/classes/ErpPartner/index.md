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
| [name](attributes/name.md) | Nama partner ERP (`res_partner`) yang disinkronkan dan disimpan untuk tampilan. |
| [objects](attributes/objects.md) | Manager bawaan `ErpPartner` yang menggunakan `GuardedQuerySet`. |
| [source_id](attributes/source_id.md) | ID unik record `res_partner` pada sistem ERP. |
| [synced_at](attributes/synced_at.md) | Timestamp pembaruan terakhir data partner ini oleh proses sync. |
| [tax_number](attributes/tax_number.md) | Nomor NPWP partner hasil pembersihan (15 atau 16 digit), atau string kosong bila tidak valid. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi model `ErpPartner` yang menambahkan constraint format 15–16 digit angka atau kosong pada `tax_number`. |
