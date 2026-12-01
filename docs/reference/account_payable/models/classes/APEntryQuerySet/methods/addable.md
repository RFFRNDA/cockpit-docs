# addable

The open APs that can still go into a batch: part of `amount` not split into installments, or a free installment.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `APEntryQuerySet`

```python
def addable()
```

## Remarks

The rule of `views._addable`, asked of a whole filter in one query and without loading an installment.
