# TimeStampedModel

Abstract base model for tracking creation and modification dates.

## Definition

- **Type:** Class
- **Namespace:** `agile.models`
- **Bases:** `ImportableModel`

```python
class TimeStampedModel
```

## Remarks

Turun dari `ImportableModel`, jadi keenam model papan SDLC ikut membawa
penanda barisnya di berkas Excel -- lihat `agile/import_models.py`.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [created_at](attributes/created_at.md) | Waktu pembuatan rekaman yang diisi otomatis saat dibuat. |
| [updated_at](attributes/updated_at.md) | Waktu pembaruan terakhir rekaman yang diperbarui otomatis saat disimpan. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi metadata yang menandai TimeStampedModel sebagai model abstrak. |
