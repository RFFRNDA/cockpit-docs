# ErpChangesApplied

What `PaymentBatch.apply_erp_changes` did: the batch it recorded (None when no line was paid) and the line counts.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.models`
- **Bases:** `NamedTuple`

```python
class ErpChangesApplied
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [recorded](attributes/recorded.md) | Instance `PaymentBatch` tercatat yang dibuat untuk menampung baris yang sudah dibayar di ERP, atau None bila tidak ada. |
| [recorded_count](attributes/recorded_count.md) | Jumlah baris draft yang sudah dibayar di ERP dan dipindahkan ke batch tercatat. |
| [removed_count](attributes/removed_count.md) | Jumlah baris draft yang pembayarannya dibatalkan di ERP sehingga dikeluarkan dari draft. |
