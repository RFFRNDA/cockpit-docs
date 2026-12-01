# with_payment_numbers

Annotate `payment_numbers`: what `APEntry.numbers` lists of the payments, joined by `NUMBERS_SEPARATOR`.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `APEntryQuerySet`

```python
def with_payment_numbers()
```

## Remarks

One text per AP, so a page naming thousands of APs, or one AP of hundreds of payments, reads no payment
row. Empty when no payment of the AP has a number.
