# Collection

What treasury keeps about collecting one document that ERP does not hold: who answers for it, when and how much it expects in, which billing papers the customer has, and how likely it is to be paid.

## Definition

- **Type:** Class
- **Namespace:** `account_receivable.models`
- **Bases:** `models.Model`

```python
class Collection
```

## Remarks

One row per document, made on its first save, and tied to it by its ERP id as `FollowUp`, so it outlives the sync.
What happened when is in the follow-ups; this holds only where things stand.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [expected_amount](attributes/expected_amount.md) | DecimalField opsional perkiraan nominal kas masuk menurut Treasury. |
| [expected_on](attributes/expected_on.md) | DateField opsional perkiraan tanggal kas masuk menurut Treasury. |
| [invoice](attributes/invoice.md) | OneToOneField (`DO_NOTHING`, `db_constraint=False`) ke `Invoice` melalui `move_id` ERP. |
| [objects](attributes/objects.md) | Manager default `Collection` berbasis `GuardedQuerySet`. |
| [paper_dates](attributes/paper_dates.md) | `[(paper key, label, date or None)]` for every paper of `CollectionPaper.PAPERS`, in that order. |
| [person_in_charge](attributes/person_in_charge.md) | ForeignKey opsional (`SET_NULL`) ke model user penanggung jawab penagihan dokumen. |
| [risk](attributes/risk.md) | CharField opsional pilihan `Collection.Risk` untuk tingkat risiko ketertagihan piutang. |

## Methods

| Method | Description |
| :--- | :--- |
| [set_papers](methods/set_papers.md) | Bring the papers to `dates`, `{paper key: date or None}`: a date writes its row, None deletes it. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi check constraint agar `expected_on` wajib terisi jika `expected_amount` tidak kosong. |
| `Risk` | Kelas `TextChoices` kategori risiko penagihan piutang (`PERFORMING`, `WATCH`, `DOUBTFUL`, `LOSS`). |
