# InvoiceStage

The stage a document's latest follow-up reached, or none yet. Needs the `stage` annotation.

## Definition

- **Type:** Class
- **Namespace:** `account_receivable.views`
- **Bases:** `Choice`

```python
class InvoiceStage(param, *, choices=None, related_model=None, max_options=None, none_found='', **kwargs)
```

## Methods

| Method | Description |
| :--- | :--- |
| [apply](methods/apply.md) | Menyaring queryset `Invoice` berdasarkan tahap tindak lanjut terakhir atau dokumen yang belum memiliki tahap. |
