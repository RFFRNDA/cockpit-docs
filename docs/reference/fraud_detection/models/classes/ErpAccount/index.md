# ErpAccount

One account of ERP's chart of accounts, synced; `sensitive` is ours and survives every sync.

## Definition

- **Type:** Class
- **Namespace:** `fraud_detection.models`
- **Bases:** `models.Model`

```python
class ErpAccount
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [code](attributes/code.md) | - |
| [display_name](attributes/display_name.md) | The name with long digit runs (bank account numbers) cut to their last four, for screens and alerts. |
| [erp_id](attributes/erp_id.md) | - |
| [group](attributes/group.md) | - |
| [name](attributes/name.md) | - |
| [named_closed](attributes/named_closed.md) | The name says closed while ERP still holds the account active: worth a word before it is ticked. |
| [retired](attributes/retired.md) | - |
| [sensitive](attributes/sensitive.md) | - |
| [synced_at](attributes/synced_at.md) | - |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |
