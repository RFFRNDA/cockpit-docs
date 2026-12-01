# AddWalletFundsView

View POST untuk menambahkan dana deposit ke wallet investor saat ini.

## Definition

- **Type:** Class
- **Namespace:** `investment_portfolio.views`
- **Bases:** `View`

```python
class AddWalletFundsView
```

## Methods

| Method | Description |
| :--- | :--- |
| [post](methods/post.md) | Memvalidasi nominal deposit positif dari POST, mencatat entri kredit `WalletEntry` bertipe `DEPOSIT` serta `PaymentTransaction`, lalu mengalihkan ke dashboard Portfolio. |
