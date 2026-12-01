# Vendor

One legal entity an AP pays. Found again by an ERP partner it holds (`sources`) or a name (`aliases`).

## Definition

- **Type:** Class
- **Namespace:** `account_payable.models`
- **Bases:** `models.Model`

```python
class Vendor
```

## Remarks

It holds as many ERP partners as ERP split the entity into, and two partners are one vendor when they give the
same tax number. `services.vendor_matching.resolve_vendor` is the one place that looks a vendor up, makes one or
joins two. The codes ERP gave it (`erp_codes`) describe the vendor and never find it.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [id](attributes/id.md) | Primary key UUID unik yang dibangkitkan otomatis untuk setiap vendor. |
| [name](attributes/name.md) | Nama entitas legal utama milik vendor. |
| [objects](attributes/objects.md) | Manager bawaan `Vendor` yang menggunakan `GuardedQuerySet`. |
| [payment_terms](attributes/payment_terms.md) | Teks syarat pembayaran vendor hingga 64 karakter. |

## Methods

| Method | Description |
| :--- | :--- |
| [absorb](methods/absorb.md) | Take everything that points at `other`, a vendor of the same entity, then delete `other`. |
| [group](methods/group.md) | `by` says vendor `other` (an id) is vendor `keep` written another way: `absorb` it, and log it as theirs. Returns a `Grouped`. |
| [record_review](methods/record_review.md) | `by`, Treasury, checks this vendor: notes it, opens `findings`, closes the open anomalies `close`. |
| [tax_numbers](methods/tax_numbers.md) | The tax numbers (NPWP) of the ERP partners this vendor holds, each once, sorted. |
