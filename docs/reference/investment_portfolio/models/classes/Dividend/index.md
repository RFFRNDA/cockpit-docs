# Dividend

Model yang mencatat pembagian dividen untuk satu `Investor` dari suatu `InvestmentProject`.

## Definition

- **Type:** Class
- **Namespace:** `investment_portfolio.models`
- **Bases:** `models.Model`

```python
class Dividend
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [amount](attributes/amount.md) | Nominal dividen yang dicatat untuk investor. |
| [created_at](attributes/created_at.md) | Timestamp waktu pencatatan dividen secara otomatis. |
| [investment_project](attributes/investment_project.md) | Relasi ForeignKey ke `InvestmentProject` sumber dividen. |
| [investor](attributes/investor.md) | Relasi ForeignKey ke `Investor` penerima dividen. |
| [payment_date](attributes/payment_date.md) | Tanggal pembayaran atau jadwal pembayaran dividen. |
| [status](attributes/status.md) | Status pembayaran dividen berdasarkan `STATUS_CHOICES` dengan nilai bawaan 'PENDING'. |
| [STATUS_CHOICES](attributes/STATUS_CHOICES.md) | Daftar pilihan status pembayaran dividen (`PENDING`, `PAID`). |
