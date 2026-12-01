# RecapResult

What `import_recap` did: the list it wrote (None when it wrote nothing), the counts, and what it did not read.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.services.facility_usage_import`
- **Bases:** `TableResult`

```python
class RecapResult(errors: list[tuple[int | None, str]] = list(), usage_list: FacilityUsageList | None = None, documents: int = 0, stages: int = 0, skipped_sheets: list = list(), unread: dict = dict())
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [documents](attributes/documents.md) | Jumlah `FacilityUsageDocument` yang berhasil disimpan ke database. |
| [skipped_sheets](attributes/skipped_sheets.md) | Daftar judul sheet yang dilewati karena tidak memiliki kolom wajib dari `SHAPES`. |
| [stages](attributes/stages.md) | Jumlah `UpasStage` yang berhasil disimpan ke database. |
| [unread](attributes/unread.md) | Kamus `{heading: jumlah sel terisi}` untuk kolom hitungan bank (`COUNTED`) yang tidak dibaca nilainya. |
| [usage_list](attributes/usage_list.md) | Instance `FacilityUsageList` yang tersimpan, atau None apabila impor gagal atau dibatalkan. |

## Methods

| Method | Description |
| :--- | :--- |
| [sentence](methods/sentence.md) | The saved list in words, with what was not read in numbers. |
