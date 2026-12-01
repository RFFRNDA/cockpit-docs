# Methods (InvoiceQuerySet)

| Method | Description |
| :--- | :--- |
| [open](open.md) | Still owing something, either way: a credit note not yet used is open too. Needs `with_figures`. |
| [paid](paid.md) | Menyaring queryset `Invoice` hanya untuk dokumen dengan sisa piutang nol (`remaining=0`). |
| [with_figures](with_figures.md) | Adds `total` (IDR), `total_currency`, `settled`, `remaining` (IDR) and `due_date`. |
