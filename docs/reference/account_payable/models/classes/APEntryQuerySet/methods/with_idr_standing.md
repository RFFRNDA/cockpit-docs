# with_idr_standing

Each AP with its three rupiah figures as plain values: `figure` (billed), `paid_figure` and `left_figure`, and `lacking`, 1 when the AP has no rate for any of them.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `APEntryQuerySet`

```python
def with_idr_standing(today)
```

## Remarks

The rule of `standing_by_vendor` for one AP, so the sum of a vendor's APs and the figures of one AP read the same columns
(`with_idr`, `with_payment_progress`, `with_idr_progress`).

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `today` | - | - |
