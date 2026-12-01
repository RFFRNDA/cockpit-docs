# by_currency

What the credit lines hold on `day`, one entry per currency of the facilities with IDR first and then by symbol: the currency, the sum of the limits (`limit`) and the rows in force (`lines`) by facility name.

## Definition

- **Type:** Method
- **Namespace:** `finance.models`
- **Class:** `FacilityLimit`

```python
def by_currency(rows, day)
```

## Remarks

`rows` are the limits newest first, read with their facility and its currency. Each line carries its own date
for the reader to judge the sum by. What is used of them is added elsewhere
(`account_payable.services.facility_usage`), where the bank's lists are.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `rows` | - | - |
| `day` | - | - |
