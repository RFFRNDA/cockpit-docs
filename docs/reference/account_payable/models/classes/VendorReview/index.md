# VendorReview

One manual check of a vendor by Treasury: who, when, and what they noted.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.models`
- **Bases:** `models.Model`

```python
class VendorReview
```

## Remarks

Never edited nor deleted, so a vendor's history stays whole. Who opened or
closed an anomaly, and when, is read from here: `VendorAnomaly` keeps no
pair of its own. Made by `Vendor.record_review`.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [note](attributes/note.md) | - |
| [reviewed_at](attributes/reviewed_at.md) | - |
| [reviewed_by](attributes/reviewed_by.md) | - |
| [vendor](attributes/vendor.md) | - |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |
