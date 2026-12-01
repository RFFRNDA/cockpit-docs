# ImportResult

Dataclass turunan `TableResult` yang mencatat jumlah AP baru, diperbarui, dan tidak berubah dari impor LC/SKBDN.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.services.instrument_import`
- **Bases:** `TableResult`

```python
class ImportResult(errors: list[tuple[int | None, str]] = list(), created: int = 0, updated: int = 0, unchanged: int = 0)
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [created](attributes/created.md) | Jumlah `APEntry` baru yang dibuat saat impor LC/SKBDN. |
| [unchanged](attributes/unchanged.md) | Jumlah baris impor yang datanya tidak berubah sehingga tidak ditulis ulang. |
| [updated](attributes/updated.md) | Jumlah `APEntry` yang diperbarui atau diadopsi dari sync ERP selama impor. |
