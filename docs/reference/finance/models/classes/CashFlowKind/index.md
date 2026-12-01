# CashFlowKind

A kind of cash movement that the matrix reports apart from ordinary cash flow.

## Definition

- **Type:** Class
- **Namespace:** `finance.models`
- **Bases:** `models.Model`

```python
class CashFlowKind
```

## Remarks

An entry with no kind is ordinary. The ETL writes the rows from the voucher
text (`cashflow_transform.KIND_BY_VOUCHER_GROUP`), so a new kind is a code
change there and a data row here, never a schema change.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [code](attributes/code.md) | CharField kode unik jenis pergerakan kas yang dirujuk oleh ETL dan kode program. |
| [name](attributes/name.md) | CharField opsional label tampilan untuk jenis pergerakan kas. |
| [objects](attributes/objects.md) | Manager default `CashFlowKind` berbasis `GuardedQuerySet`. |
