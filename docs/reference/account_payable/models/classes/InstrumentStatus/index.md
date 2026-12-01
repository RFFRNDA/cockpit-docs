# InstrumentStatus

The status Treasury gives an LC or SKBDN, as it writes it (`C`, `E`, ...), and the Status UPAS and Status Dokumen the bank's recap writes (`FacilityUsageDocument.upas_status`, `UpasStage.document_status`).

## Definition

- **Type:** Class
- **Namespace:** `account_payable.models`
- **Bases:** `models.Model`

```python
class InstrumentStatus
```

## Remarks

The list is Treasury's and still growing, so a lookup table rather than choices. Rows are created on first use
(`named`), never by migration.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [name](attributes/name.md) | - |

## Methods

| Method | Description |
| :--- | :--- |
| [named](methods/named.md) | - |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |
