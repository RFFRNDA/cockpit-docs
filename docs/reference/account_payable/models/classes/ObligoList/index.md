# ObligoList

What the bank says the company owes it under one facility, as of a day: the list Treasury pastes from the bank. Whoever pastes it may not know the facility, so it can be left out.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.models`
- **Bases:** `BankSnapshot`

```python
class ObligoList
```

## Remarks

The lines are free text of the sheet, held as a BTD and, when the sheet gives them, a vendor, a due date and the day
the bank disbursed; whether a line is right or leaves one of those empty is read when the page is drawn
(`services.obligo_check`) and stored nowhere.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [KIND](attributes/KIND.md) | Konstanta label jenis daftar (`'Obligo'`) untuk tampilan `__str__` pada `ObligoList`. |
