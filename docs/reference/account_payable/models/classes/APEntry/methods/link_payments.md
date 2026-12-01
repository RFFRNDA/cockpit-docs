# link_payments

Point each live ERP payment without an installment at a matching one, except those treasury let go of.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `APEntry`

```python
def link_payments()
```

## Remarks

A payment synced before treasury scheduled this AP had nothing to link
to then, and only its turn to paid would link it later: until then an
AP without termin read "Not linked yet".
