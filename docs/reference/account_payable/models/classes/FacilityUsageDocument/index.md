# FacilityUsageDocument

One SKBDN or bank guarantee of a `FacilityUsageList`, as the bank's recap writes it.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.models`
- **Bases:** `models.Model`

```python
class FacilityUsageDocument
```

## Remarks

A document is not a row of the sheet: it takes several rows there, one for each stage of its UPAS (`UpasStage`),
and is read once per upload, so it is no `InstrumentTerms`, which is one row per AP. `number` stays as the sheet
writes it; documents are matched by `document_key` of it. Only the number and the product must be there: whoever
reads the list sees what the rest leaves empty. `amount` is in the currency of the list's facility. The vendor is
left empty for a guarantee, whose receiver reads as a customer.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [amount](attributes/amount.md) | - |
| [expires_on](attributes/expires_on.md) | - |
| [instrument](attributes/instrument.md) | - |
| [issued_on](attributes/issued_on.md) | - |
| [note](attributes/note.md) | - |
| [number](attributes/number.md) | - |
| [project](attributes/project.md) | - |
| [term_days](attributes/term_days.md) | Days from issue to expiry, or None while either is empty. Counted when asked, never stored. |
| [upas_status](attributes/upas_status.md) | - |
| [usage_list](attributes/usage_list.md) | - |
| [vendor](attributes/vendor.md) | - |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |
