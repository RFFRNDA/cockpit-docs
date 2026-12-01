# FundingAdjustment

A signed amount counted into a campaign's funding total, and into its round's when it has one.

## Definition

- **Type:** Class
- **Namespace:** `investment_marketplace.models`
- **Bases:** `models.Model`

```python
class FundingAdjustment
```

## Remarks

Written by investment_marketplace/0011 where a stored `funding_received` or`raised_amount` differed from the sum of its investments, so the figure
people had been shown did not move when totals became sums. `reason` says
which stored figure it reconciles.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [amount](attributes/amount.md) | Nominal penyesuaian dana bertanda (signed) yang dihitung ke total pendanaan campaign. |
| [created_at](attributes/created_at.md) | Timestamp waktu pembuatan baris penyesuaian dana secara otomatis. |
| [investment_project](attributes/investment_project.md) | Relasi ForeignKey ke `InvestmentProject` yang menerima penyesuaian dana dengan proteksi PROTECT. |
| [investment_round](attributes/investment_round.md) | Relasi ForeignKey opsional ke `InvestmentRound` terkait dengan perilaku `SET_NULL` saat round dihapus. |
| [reason](attributes/reason.md) | Keterangan teks mengenai alasan penyesuaian dana atau angka tersimpan yang direkonsiliasi. |
