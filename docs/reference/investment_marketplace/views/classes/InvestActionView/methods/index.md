# Methods (InvestActionView)

| Method | Description |
| :--- | :--- |
| [post](post.md) | Memvalidasi nominal investasi dan tiket minimum, lalu dalam transaksi atomik mengunci campaign, membuat `Investment`, mendebit wallet via `WalletEntry.debit_for()`, mencatat deposit ke `EscrowTransaction`, dan membuat `PaymentTransaction`. |
| [selected_round](selected_round.md) | The posted round, else the first active round that is not yet full. |
