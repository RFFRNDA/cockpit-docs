# btd_key

One spelling of a BTD/VER number: sequence without leading zeros, two-digit month, two-digit year (`N/VER/MM/YY`).

## Definition

- **Type:** Function
- **Namespace:** `account_payable.services.btd_ver`

```python
def btd_key(number: str | None) -> str
```

## Remarks

The month may be Roman or in digits and the year in two or four, so `0012/ver/VIII/2026` and `12/VER/08/26` are
one number. A text that is not such a number comes back stripped and upper-cased, not refused: whether a BTD
is right is for the reader of the list to see.

DEBT: the list of an AP (`APEntry.btd_vers`) still shows each spelling it finds on its payments as its own line.
The owner of the AP panel deciding to show the folded number there removes it.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `number` | `str \| None` | - |
