# ap_attention

What waits for Treasury to look at (`services.attention`): payments the sync held out of the AP list, payments in an AP that ERP reads as no payable, approvals on hold, the lines of an Obligo list that the payments do not bear out, the documents of a facility usage list that the APs and ERP do not bear out, and vendors whose names read alike (`vendor_group` and `vendor_distinct` answer those).

## Definition

- **Type:** Function
- **Namespace:** `account_payable.views`

```python
def ap_attention(request)
```

## Remarks

Read by the people who sync, who see everything but the vendors and Facility usage, by those who answer vendors, who
see only those, and by those who read Facility usage, who see only its documents; the AP list links here while
anything waits for the reader. A row of an Obligo line opens the Obligo page for whoever may read it.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |
