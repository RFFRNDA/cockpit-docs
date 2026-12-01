# with_number_text

Alias `number_text`: what `APEntry.number` joins (the numbers of its ERP payments, else its document number), so a list can be put in order by the number it prints. A subquery over the payments of each AP, worked out only by a query that orders by it.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `APEntryQuerySet`

```python
def with_number_text()
```
