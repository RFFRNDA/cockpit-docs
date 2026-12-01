# TableResult

Dataclass dasar hasil pembacaan atau impor tabel yang menampung daftar pasangan `(baris, pesan error)`.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.services.table_import`

```python
class TableResult(errors: list[tuple[int | None, str]] = list())
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [errors](attributes/errors.md) | Daftar tuple `(nomor baris Excel atau None, pesan error)` selama pembacaan atau validasi. |
| [ok](attributes/ok.md) | Properti boolean yang bernilai benar ketika daftar `errors` kosong. |
