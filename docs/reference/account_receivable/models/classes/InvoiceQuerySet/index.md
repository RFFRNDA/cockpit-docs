# InvoiceQuerySet

QuerySet khusus `Invoice` untuk menganotasi angka piutang serta menyaring dokumen terbuka atau lunas.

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
| [paid](methods/paid.md) | Menyaring queryset `Invoice` hanya untuk dokumen dengan sisa piutang nol (`remaining=0`). |
| [with_figures](methods/with_figures.md) | Adds `total` (IDR), `total_currency`, `settled`, `remaining` (IDR) and `due_date`. |
