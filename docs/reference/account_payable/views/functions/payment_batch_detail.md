# payment_batch_detail

Draft: Treasury's line list. Under Treasury review, in review and finalized: the approval matrix. Recorded: the line list, closed.

## Definition

- **Type:** Function
- **Namespace:** `account_payable.views`

```python
def payment_batch_detail(request, pk)
```

## Remarks

The same address answers the rows of the matrix alone when it carries `rows` (the next chunk, which a scroll asks
for, or `lines` read again after an answer), and takes the post of the dialog that writes an allocation.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |
| `pk` | - | - |
