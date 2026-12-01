# Pasted

What `parse` read: the lines, the problems with their sheet lines, and `{heading: filled cells not read}`.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.services.obligo_import`
- **Bases:** `NamedTuple`

```python
class Pasted
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [problems](attributes/problems.md) | Daftar tuple `(nomor baris sheet, pesan masalah)` untuk baris yang gagal diparse. |
| [rows](attributes/rows.md) | Daftar tuple `(nomor baris sheet, Line)` untuk baris Obligo yang valid. |
| [unread](attributes/unread.md) | Kamus `{heading: jumlah sel terisi}` untuk kolom bertipe `unread` yang tidak disimpan. |
