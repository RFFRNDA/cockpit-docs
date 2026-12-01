# VendorRow

One row of the vendor list: the vendor, what its invoices stand at and what it is flagged for, and its latest verification.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.views`

```python
class VendorRow(vendor: Vendor, anomalies: int, standing: VendorStanding | None, last: VendorReview | None)
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [anomalies](attributes/anomalies.md) | - |
| [last](attributes/last.md) | - |
| [never_verified](attributes/never_verified.md) | - |
| [open_anomaly](attributes/open_anomaly.md) | - |
| [standing](attributes/standing.md) | - |
| [vendor](attributes/vendor.md) | - |
