# Restoration

When the used part of a facility's limit becomes available again (`FacilityLimit.restoration`).

## Definition

- **Type:** Class
- **Namespace:** `finance.models`
- **Bases:** `models.TextChoices`

```python
class Restoration
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [NEVER](attributes/NEVER.md) | Pilihan `never` yang menandakan limit terpakai tidak pulih setelah pelunasan. |
| [ON_REPAYMENT](attributes/ON_REPAYMENT.md) | Pilihan `on_repayment` yang menandakan limit pulih bertahap setiap kali dokumen dilunasi. |
| [WHEN_ALL_REPAID](attributes/WHEN_ALL_REPAID.md) | Pilihan `when_all_repaid` yang menandakan limit pulih penuh setelah seluruh kewajiban lunas. |
