# CollectionPaper

One billing paper the customer has for a document, and the day it reached that point.

## Definition

- **Type:** Class
- **Namespace:** `account_receivable.models`
- **Bases:** `models.Model`

```python
class CollectionPaper
```

## Remarks

A row per paper, so a paper is added to `PAPERS` without a migration, and one that needs a number or a file of
its own takes a column here. `paper` is a key of `PAPERS`, checked by the form as `FlagReview.rule` is.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [collection](attributes/collection.md) | ForeignKey (`CASCADE`) ke `Collection` pemilik catatan kelengkapan berkas penagihan. |
| [happened_on](attributes/happened_on.md) | DateField tanggal berkas penagihan mencapai tahapan tersebut. |
| [objects](attributes/objects.md) | Manager default `CollectionPaper` berbasis `GuardedQuerySet`. |
| [paper](attributes/paper.md) | CharField kunci jenis berkas penagihan sesuai daftar `CollectionPaper.PAPERS`. |
| [PAPERS](attributes/PAPERS.md) | Tuple pasangan `(key, label)` jenis berkas penagihan pelanggan (`tax_invoice`, `handover`, `received`). |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi urutan berdasarkan `collection` dan `paper` serta unique constraint per pasangan keduanya. |
