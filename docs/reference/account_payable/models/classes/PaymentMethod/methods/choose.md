# choose

Record that `entry`, an LC or SKBDN, is paid out of cash (`facility` None) or by drawing on `facility`.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `PaymentMethod`

```python
def choose(entry, facility=None, by=None)
```

## Remarks

Asking for what is chosen already changes nothing. A change is refused once a termin of the AP is in a proposal
that was already submitted: the cash that proposal showed was figured with the old choice, and members decided
against it (the same reason the Excel import freezes an amount there, `services/instrument_import.py`).

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `entry` | - | - |
| `facility` | - | `None` |
| `by` | - | `None` |
