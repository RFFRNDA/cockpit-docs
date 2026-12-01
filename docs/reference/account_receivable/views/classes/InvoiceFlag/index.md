# InvoiceFlag

The rules of the watchlist, so a flag counted on the overview opens the very invoices it counts.

## Definition

- **Type:** Class
- **Namespace:** `account_receivable.views`
- **Bases:** `Choice`

```python
class InvoiceFlag(param, *, choices=None, related_model=None, max_options=None, none_found='', **kwargs)
```

## Methods

| Method | Description |
| :--- | :--- |
| [apply](methods/apply.md) | Menyaring queryset `Invoice` menggunakan aturan watchlist `watchlist.flagged` untuk tanggal hari ini. |
