# with_erp_state

Annotate `erp_state`, for every row in one query: 'paid', 'taken_back' or '' (see `paid`, `taken_back`).

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `InstallmentQuerySet`

```python
def with_erp_state()
```

## Remarks

`Installment.erp_state` returns the annotation when the row came with it.
