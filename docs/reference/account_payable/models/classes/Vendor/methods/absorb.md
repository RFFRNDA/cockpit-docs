# absorb

Take everything that points at `other`, a vendor of the same entity, then delete `other`.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `Vendor`

```python
def absorb(other)
```

## Remarks

Its APs, reviews, aliases, ERP partners, codes, Obligo lines and bank documents become this vendor's, so nothing Treasury
recorded is lost. Cannot be undone: the two stay one vendor, and `other.name` lives on as an alias. Its
payment terms come along when this vendor has none.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `other` | - | - |
