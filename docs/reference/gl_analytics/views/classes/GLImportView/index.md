# GLImportView

Upload the ledger export. Each upload replaces every row: the export has no line id to match a row on.

## Definition

- **Type:** Class
- **Namespace:** `gl_analytics.views`
- **Bases:** `View`

```python
class GLImportView
```

## Methods

| Method | Description |
| :--- | :--- |
| [get](methods/get.md) | Merender halaman formulir unggah ekspor General Ledger (`gl_analytics/import.html`). |
| [post](methods/post.md) | Membaca file `.xlsx` atau `.csv` secara streaming, mengganti seluruh baris `GLEntry` dalam transaksi atomik, dan menyisipkan entri baru secara batch. |
