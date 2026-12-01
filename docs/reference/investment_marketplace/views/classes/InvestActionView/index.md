# InvestActionView

Invest from the simulated investor's wallet into a campaign.

## Definition

- **Type:** Class
- **Namespace:** `investment_marketplace.views`
- **Bases:** `View`

```python
class InvestActionView
```

## Remarks

Campaign totals, round totals, the escrow balance and the wallet balance are
all sums of the rows written here, so nothing is incremented in place. The
campaign row is locked first: investments in one campaign go one at a time,
and a round cannot be closed by one request while another still reads it open.

## Methods

| Method | Description |
| :--- | :--- |
| [post](methods/post.md) | Memvalidasi nominal investasi dan tiket minimum, lalu dalam transaksi atomik mengunci campaign, membuat `Investment`, mendebit wallet via `WalletEntry.debit_for()`, mencatat deposit ke `EscrowTransaction`, dan membuat `PaymentTransaction`. |
| [selected_round](methods/selected_round.md) | The posted round, else the first active round that is not yet full. |
