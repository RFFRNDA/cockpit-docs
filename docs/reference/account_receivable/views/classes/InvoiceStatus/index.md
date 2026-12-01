# InvoiceStatus

Open, overdue or paid: read off what an invoice still owes today, which is not a column of its own.

## Definition

- **Type:** Class
- **Namespace:** `account_receivable.views`
- **Bases:** `Choice`

```python
class InvoiceStatus(param, *, choices=None, related_model=None, max_options=None, none_found='', **kwargs)
```

## Remarks

Outstanding is a term still owing, as the overview's card counts it. A credit or receipt not yet used is not:
the watchlist's flags open those.

## Methods

| Method | Description |
| :--- | :--- |
| [apply](methods/apply.md) | Menyaring queryset `Invoice` berdasarkan status `open`, `overdue`, `due_soon`, atau `paid`. |
