# eac_floor

Menghitung batas bawah EAC sebagai `actual` ditambah nilai terbesar antara sisa anggaran atau sisa komitmen terbuka.

## Definition

- **Type:** Function
- **Namespace:** `budget_cash.services`

```python
def eac_floor(cb: Decimal, committed: Decimal, actual: Decimal) -> Decimal
```

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `cb` | `Decimal` | - |
| `committed` | `Decimal` | - |
| `actual` | `Decimal` | - |
