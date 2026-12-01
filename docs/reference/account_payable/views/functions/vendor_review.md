# vendor_review

Treasury records one verification of a vendor, one action per button.

## Definition

- **Type:** Function
- **Namespace:** `account_payable.views`

```python
def vendor_review(request, pk)
```

## Remarks

`checked`: looked and found nothing; `anomaly`: a finding; `close`: an open
anomaly followed up. Each is one `Vendor.record_review`.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |
| `pk` | - | - |
