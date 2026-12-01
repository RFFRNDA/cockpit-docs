# mark_opened

`by` records that the bank opened LC or SKBDN `pk`, with the terms it holds; returns `(column, message)` errors.

## Definition

- **Type:** Function
- **Namespace:** `account_payable.services.instrument_import`

```python
def mark_opened(by, pk, values) -> list[tuple[str | None, str]]
```

## Remarks

The same call changes the terms of one already opened. All three may be empty: the row is what says it is opened
(`InstrumentTerms`), so an LC the bank opened without a word on collateral or expiry still leaves the outstanding
list. Only a payable added here, as the register lists them.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `by` | - | - |
| `pk` | - | - |
| `values` | - | - |
