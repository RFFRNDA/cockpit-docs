# vendor_total_idr

`(IDR total, line count)` of the lines of this proposal whose AP is `vendor_id`'s; the total is None if one has no rate.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `PaymentBatch`

```python
def vendor_total_idr(vendor_id)
```

## Remarks

One query for the vendor's lines, priced as every other figure of the proposal is (`_priced`, `_idr_sum`).

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `vendor_id` | - | - |
