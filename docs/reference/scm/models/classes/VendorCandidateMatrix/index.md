# VendorCandidateMatrix

The Sourcing Engine. Maps one catalog item to multiple prospective vendors with distinct variables (lead time, cost, MOQ).

## Definition

- **Type:** Class
- **Namespace:** `scm.models`
- **Bases:** `models.Model`

```python
class VendorCandidateMatrix
```

## Remarks

The price lives in ``VendorPriceHistory`` only; ``current_price()`` reads the
row in force. A copy here was rewritten on save and never followed an edit
made to the history.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [component](attributes/component.md) | Relasi ForeignKey ke komponen `MaterialCatalog` yang dipetakan ke vendor. |
| [lead_time_days](attributes/lead_time_days.md) | Estimasi waktu manufaktur dan pengiriman hingga gerbang galangan dalam hari. |
| [moq](attributes/moq.md) | Minimum Order Quantity yang dipersyaratkan oleh vendor pada rute ini. |
| [notes](attributes/notes.md) | Catatan ketentuan khusus atau masa berlaku penawaran pada rute kandidat. |
| [vendor](attributes/vendor.md) | Relasi ForeignKey ke `Vendor` kandidat pemasok komponen terkait. |

## Methods

| Method | Description |
| :--- | :--- |
| [currency_in_force](methods/currency_in_force.md) | The currency of the price in force on ``on_date`` as a query expression, for a filter of a list of routes. |
| [current_price](methods/current_price.md) | The history row in force on ``on_date`` (today by default), or None. |
| [set_price](methods/set_price.md) | Record a price from ``effective_date`` on, unless the row there already says so. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |
