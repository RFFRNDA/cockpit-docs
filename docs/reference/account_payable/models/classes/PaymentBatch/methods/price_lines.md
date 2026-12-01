# price_lines

Fill `idr_by_installment` at `rates` from the lines already loaded, with `installment__ap_entry`: no query.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `PaymentBatch`

```python
def price_lines(rates, lines=None)
```

## Remarks

For a caller that lists many batches with one rate book and one prefetch. A caller that loaded this batch's
lines itself (`matrix.lines_of`) passes them as `lines`.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `rates` | - | - |
| `lines` | - | `None` |
