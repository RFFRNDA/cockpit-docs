# treasury_kept

`{ERP id: KEPT_*}` for the `payments` Treasury made something of, which the sync keeps where they are.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `ErpPayment`

```python
def treasury_kept(payments, installments=None)
```

## Remarks

A line of a submitted proposal and a payment recorded as paid sit on the installment made for the payment
(`InstallmentSource`), and the record wins when both are there. A tie made by hand sits on the payment's own row
(`installment_link`, `also_pays`; a legacy tie to an installment of Treasury's own plan is as firm, `link_installment`
never clears it) and deleting the row deletes it, which nothing automatic makes again. `installments` are the
installments of the AP when the caller holds them under a lock, so a record made meanwhile waits.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `payments` | - | - |
| `installments` | - | `None` |
