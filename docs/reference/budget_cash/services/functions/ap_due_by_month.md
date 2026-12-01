# ap_due_by_month

`({month: IDR}, unpaid total, open AP count, APs skipped for lack of a rate)` for one project code.

## Definition

- **Type:** Function
- **Namespace:** `budget_cash.services`

```python
def ap_due_by_month(code: str, today: date, rates) -> tuple[dict[date, Decimal], Decimal, int, int]
```

## Remarks

An AP charged to several projects is split evenly between them, the share the
AP module itself uses until a per-project amount exists (`APEntryProject`).

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `code` | `str` | - |
| `today` | `date` | - |
| `rates` | - | - |
