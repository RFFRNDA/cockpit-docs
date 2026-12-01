# whole_number

`text` as an int when it is 1 to `MAX_NUMBER_DIGITS` ASCII digits, else None.

## Definition

- **Type:** Function
- **Namespace:** `account_payable.services.request_numbers`

```python
def whole_number(text)
```

## Remarks

`str.isdigit` alone also accepts '²' and the digits of other scripts, which `int` then refuses.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `text` | - | - |
