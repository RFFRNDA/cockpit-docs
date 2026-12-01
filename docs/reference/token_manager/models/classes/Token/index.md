# Token

Model to store API tokens for external services

## Definition

- **Type:** Class
- **Namespace:** `token_manager.models`
- **Bases:** `models.Model`

```python
class Token
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [created_at](attributes/created_at.md) | Waktu pembuatan record Token yang diisi otomatis saat baris pertama kali dibuat. |
| [is_active](attributes/is_active.md) | Penanda boolean status aktif Token dengan nilai default True. |
| [service_name](attributes/service_name.md) | Nama layanan eksternal terkait Token sepanjang maksimal 100 karakter. |
| [token_value](attributes/token_value.md) | Nilai Token API sepanjang maksimal 500 karakter. |
| [updated_at](attributes/updated_at.md) | Waktu pembaruan terakhir record Token yang diperbarui otomatis setiap kali disimpan. |
| [user](attributes/user.md) | Relasi ForeignKey ke user pemilik Token dengan penghapusan cascade. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Menetapkan unique_together pada user dan service_name serta label verbose tunggal dan jamak untuk model Token. |
