# post

Memvalidasi nominal investasi dan tiket minimum, lalu dalam transaksi atomik mengunci campaign, membuat `Investment`, mendebit wallet via `WalletEntry.debit_for()`, mencatat deposit ke `EscrowTransaction`, dan membuat `PaymentTransaction`.

## Definition

- **Type:** Method
- **Namespace:** `investment_marketplace.views`
- **Class:** `InvestActionView`

```python
def post(request, pk)
```

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |
| `pk` | - | - |
