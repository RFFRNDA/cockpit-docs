# AppliedTies

What `APEntry.apply_ties` did: payments tied, what became of the resize (`RESIZE*`), and the new amount when `RESIZED` or `REMAINDER`.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.models`
- **Bases:** `NamedTuple`

```python
class AppliedTies
```

## Remarks

`covered` counts the installments posted payments also paid.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [covered](attributes/covered.md) | - |
| [resize](attributes/resize.md) | - |
| [resized_to](attributes/resized_to.md) | - |
| [tied](attributes/tied.md) | - |
