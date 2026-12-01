# InvoiceQuerySet

## Definition

- **Type:** Class
- **Namespace:** `account_receivable.models`
- **Bases:** `GuardedQuerySet`

```python
class InvoiceQuerySet
```

## Methods

| Method | Description |
| :--- | :--- |
| [open](methods/open.md) | Still owing something, either way: a credit note not yet used is open too. Needs `with_figures`. |
| [paid](methods/paid.md) | - |
| [with_figures](methods/with_figures.md) | Adds `total` (IDR), `total_currency`, `settled`, `remaining` (IDR) and `due_date`. |
