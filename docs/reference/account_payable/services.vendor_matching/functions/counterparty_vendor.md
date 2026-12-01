# counterparty_vendor

The vendor a counterparty of a document typed in is, made when it is new; None for a name with no letter or digit.

## Definition

- **Type:** Function
- **Namespace:** `account_payable.services.vendor_matching`

```python
def counterparty_vendor(name: str) -> Vendor | None
```

## Remarks

An LC/SKBDN always pays a counterparty, often a foreign one without PT/CV in its name, so a name the PT/CV rule
rejects still becomes a Vendor. For the file of LC/SKBDN and for the Obligo lists.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `name` | `str` | - |
