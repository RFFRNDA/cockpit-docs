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
| [documents](attributes/documents.md) | - |
| [skipped_sheets](attributes/skipped_sheets.md) | - |
| [stages](attributes/stages.md) | - |
| [unread](attributes/unread.md) | - |
| [usage_list](attributes/usage_list.md) | - |

## Methods

| Method | Description |
| :--- | :--- |
| [sentence](methods/sentence.md) | The saved list in words, with what was not read in numbers. |
