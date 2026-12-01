# import_pasted

Import every payment number of `pasted` (see `_tokens`) as `by`'s batch, or none; a row is a line of it.

## Definition

- **Type:** Function
- **Namespace:** `account_payable.services.batch_import`

```python
def import_pasted(pasted, by, *, draft=None, new_note=None) -> BatchImportResult
```

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `pasted` | - | - |
| `by` | - | - |
| `draft` | - | `None` |
| `new_note` | - | `None` |
