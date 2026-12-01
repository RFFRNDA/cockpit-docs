# with_figures

Adds `total` (IDR), `total_currency`, `settled`, `remaining` (IDR) and `due_date`.

## Definition

- **Type:** Method
- **Namespace:** `account_receivable.models`
- **Class:** `InvoiceQuerySet`

```python
def with_figures(as_of=None)
```

## Remarks

Each sum is its own subquery. Summing lines and settlements through one join would count a line's balance
once per settlement on it.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `as_of` | - | `None` |
