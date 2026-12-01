# vendor_detail

One vendor, in two tabs: its APs, and Treasury's anomalies with every verification.

## Definition

- **Type:** Function
- **Namespace:** `account_payable.views`

```python
def vendor_detail(request, pk)
```

## Remarks

Read by the people who read an AP's page; only Treasury records (`vendor_review`). The history table is built only
on its own tab.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |
| `pk` | - | - |
