# InvoiceAge

The aging's groups, read off the open terms, so a cell of the stage heatmap opens the documents it counts.

## Definition

- **Type:** Class
- **Namespace:** `account_receivable.views`
- **Bases:** `Choice`

```python
class InvoiceAge(param, *, choices=None, related_model=None, max_options=None, none_found='', **kwargs)
```

## Methods

| Method | Description |
| :--- | :--- |
| [apply](methods/apply.md) | Menyaring queryset `Invoice` berdasarkan kelompok rentang hari keterlambatan dari termin yang masih terbuka. |
