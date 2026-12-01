# ChangeSimulatedInvestorView

View untuk mengganti profil `Investor` simulasi yang disimpan pada session.

## Definition

- **Type:** Class
- **Namespace:** `investment_marketplace.views`
- **Bases:** `View`

```python
class ChangeSimulatedInvestorView
```

## Methods

| Method | Description |
| :--- | :--- |
| [get](methods/get.md) | Memperbarui `simulated_investor_id` di session sesuai parameter `investor_id` lalu mengalihkan pengguna ke tujuan `next` yang tervalidasi melalui `url_aman()`. |
