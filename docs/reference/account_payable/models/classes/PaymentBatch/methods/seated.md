# seated

The `people` who belong to this batch's matrix: the demo people in a trial run, everyone else in a real one.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `PaymentBatch`

```python
def seated(people, here)
```

## Remarks

### DEBT: only the columns and the cells `submit` fills follow the line; `decide` and `finalize` still accept a
### demo persona on a real batch and a real account on a trial run, so a persona CEO can close a real batch.
### Refusing the other kind there removes it; it needs the persona switch to say which batch it is acting on.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `people` | - | - |
| `here` | - | - |
