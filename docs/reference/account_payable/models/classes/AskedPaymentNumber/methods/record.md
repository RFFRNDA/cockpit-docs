# record

Note that a run read `numbers` from ERP now, and drop the rows that have left the window.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `AskedPaymentNumber`

```python
def record(numbers)
```

## Remarks

A token longer than any payment number is left out: no ERP payment carries it, and the column would refuse it.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `numbers` | - | - |
