# group

`by` says vendor `other` (an id) is vendor `keep` written another way: `absorb` it, and log it as theirs. Returns a `Grouped`.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `Vendor`

```python
def group(keep, other, by)
```

## Remarks

What the page of lookalikes offers, as `record_review` is what the page of a vendor offers. It asks for the
Delete level of `VENDORS`, not Edit: a vendor goes, with every link to it, and the merge cannot be undone.
The audit log keeps the name of the vendor that went, the one that stays and the number of APs that moved. ERP
is not touched: the next sync finds the partners of both under this vendor.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `keep` | - | - |
| `other` | - | - |
| `by` | - | - |
