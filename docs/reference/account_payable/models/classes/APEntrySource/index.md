# APEntrySource

A vendor bill an `APEntry` from ERP pays, other than the ERP payments that made it.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.models`
- **Bases:** `ERPSourceBase`

```python
class APEntrySource
```

## Remarks

`ERP_BILL_SOURCE` records a vendor bill (`source_id` is `account_move.id`)
that the live payments of an AP from ERP pay. The unique constraint makes it
one AP per bill, and the plain FK lets one AP hold several bills, since one
payment may pay two. Written once by the sync (`APEntryLoader._claim_bills`)
and moved only when two APs of one document are joined (`APEntry.absorb`): it says which AP took the bill, not
where ERP links it now.
What ERP says is left on the bill hangs on the claim as `BillRemaining`.

APs from ERP are still recognised by their `ErpPayment` rows, not by a row
here: one ERP payment belongs to exactly one AP, and one AP may hold
several, which is the opposite of what this table used to model with`split_index` (dropped in 0019). An AP an import made is marked by`ImportedDocument` instead; its rows here (`LEGACY_IMPORT_SOURCE`, with the
AP's own pk as `source_id`) moved there in migration 0044, except on the
APs it could not key, which keep theirs (`APEntryQuerySet.imported`).

## Attributes

| Attribute | Description |
| :--- | :--- |
| [entry](attributes/entry.md) | Relasi foreign key ke `APEntry` yang memegang klaim sumber tagihan vendor atau penanda impor lama. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi model `APEntrySource` yang menjaga keunikan pasangan `source_table` dan `source_id`. |
