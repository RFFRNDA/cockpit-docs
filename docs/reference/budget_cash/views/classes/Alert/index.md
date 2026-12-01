# Alert

Dataclass pill peringatan proyek (`severity` dan `title`) yang ditampilkan pada daftar portfolio.

## Definition

- **Type:** Class
- **Namespace:** `budget_cash.views`

```python
class Alert(severity: str, title: str)
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [severity](attributes/severity.md) | Tingkat keparahan pill peringatan pada portfolio (`'danger'` atau `'warn'`). |
| [title](attributes/title.md) | Teks judul ringkas peringatan yang ditampilkan pada pill portfolio. |
