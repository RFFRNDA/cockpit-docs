# taken_back

ERP took the payment back: not paid, no live ERP payment realizes it, and ERP dropped one or more of its payments.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `InstallmentQuerySet`

```python
def taken_back()
```

## Remarks

Dropped means a dead payment (`DEAD_STATES`) is tied to it or also pays it, or its AP is cancelled
(`APEntryQuerySet.cancelled`), which also covers a payment that died before any was tied. A live payment
beside the dead one (a re-issue still in draft) realizes it again, so it is not taken back.
