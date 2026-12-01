# DisbursementRejectView

Admin rejects one disbursement request, with a required reason.

## Definition

- **Type:** Class
- **Namespace:** `shipfund.views`
- **Bases:** `ButuhIzin`, `View`

```python
class DisbursementRejectView
```

## Remarks

The row is neither deleted nor replaced: it goes back to the owner as`DITOLAK`, is corrected through `DisbursementUpdateView`, and saving it
resubmits it. The milestone is untouched (the request for money is
rejected, not the work), and so is the ledger: no instruction exists
before `DISETUJUI`.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [izin](attributes/izin.md) | - |

## Methods

| Method | Description |
| :--- | :--- |
| [post](methods/post.md) | - |
