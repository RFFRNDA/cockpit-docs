# UploadedNumbers

What an upload lists, read and not imported: `numbers` is `[(row, number)]`, empty when `errors` say why not.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.services.batch_import`
- **Bases:** `TableResult`

```python
class UploadedNumbers(errors: list[tuple[int | None, str]] = list(), numbers: list[tuple[int, str]] = list())
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [numbers](attributes/numbers.md) | Daftar pasangan `(row, number)` yang berhasil dibaca dari berkas `.xlsx` tanpa langsung diimpor. |
