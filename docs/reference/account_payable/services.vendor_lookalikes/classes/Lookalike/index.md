# Lookalike

Two vendors, as `VendorDistinct.pair` orders them, and how alike their names are (exactly, as a fraction).

## Definition

- **Type:** Class
- **Namespace:** `account_payable.services.vendor_lookalikes`
- **Bases:** `NamedTuple`

```python
class Lookalike
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [first](attributes/first.md) | UUID vendor pertama (ID lebih kecil) pada pasangan nama mirip. |
| [score](attributes/score.md) | Skor kemiripan Dice antar-trigram kedua nama vendor dalam bentuk `Fraction`. |
| [second](attributes/second.md) | UUID vendor kedua (ID lebih besar) pada pasangan nama mirip. |
