# SCFTrancheActionView

View endpoint JSON untuk memproses transisi status `SupplyChainFinancingTranche`.

## Definition

- **Type:** Class
- **Namespace:** `financing_partner.views`
- **Bases:** `View`

```python
class SCFTrancheActionView
```

## Methods

| Method | Description |
| :--- | :--- |
| [apply](methods/apply.md) | Move `tranche` one step; utilisation follows from the tranche statuses. |
| [post](methods/post.md) | Membaca JSON `tranche_id` dan `action` dari request, mengunci tranche dalam transaksi atomik lalu memanggil `apply()`, dan mengembalikan HTTP 400 jika terjadi `ValidationError`. |
