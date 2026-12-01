# refused_by_open_batch

`{pk: code}` of the rows here that cannot go into a new open batch: 'ap_not_open', 'paid' or 'in_another_batch'.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `InstallmentQuerySet`

```python
def refused_by_open_batch()
```

## Remarks

The rules of `PaymentBatch.add_installments`, written once and answerable per row. 'paid' also covers a
row paid by treasury outside ERP; 'in_another_batch' is `locked`.
