# Methods (SCFTrancheActionView)

| Method | Description |
| :--- | :--- |
| [apply](apply.md) | Move `tranche` one step; utilisation follows from the tranche statuses. |
| [post](post.md) | Membaca JSON `tranche_id` dan `action` dari request, mengunci tranche dalam transaksi atomik lalu memanggil `apply()`, dan mengembalikan HTTP 400 jika terjadi `ValidationError`. |
