# load

Read what the tables hold for ``entries`` (`Entry`), and make the partners they name that are missing.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.services.vendor_matching`
- **Class:** `VendorBook`

```python
def load(entries, create=True)
```

## Remarks

``entries`` come in the order the run asks for them: a partner two entries give differently is made from the
first. ``create=False`` writes nothing.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `entries` | - | - |
| `create` | - | `True` |
