# Investment

Model yang mencatat satu transaksi penempatan dana investor ke suatu `InvestmentProject` dan opsional ke `InvestmentRound`.

## Definition

- **Type:** Class
- **Namespace:** `investment_portfolio.models`
- **Bases:** `models.Model`

```python
class Investment
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [amount](attributes/amount.md) | Nominal dana yang ditempatkan dalam investasi. |
| [created_at](attributes/created_at.md) | Timestamp waktu pencatatan investasi secara otomatis. |
| [investment_project](attributes/investment_project.md) | Relasi ForeignKey ke `InvestmentProject` tujuan investasi dengan proteksi PROTECT. |
| [investment_round](attributes/investment_round.md) | Relasi ForeignKey opsional ke `InvestmentRound` terkait dengan perilaku `SET_NULL` saat round dihapus. |
| [investor](attributes/investor.md) | Relasi ForeignKey ke `Investor` pemilik investasi. |
| [shares](attributes/shares.md) | Percent of the campaign's funding target this investment holds (1.5 is 1.5%). |
