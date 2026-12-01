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
| [amount](attributes/amount.md) | - |
| [created_at](attributes/created_at.md) | - |
| [investment_project](attributes/investment_project.md) | - |
| [investment_round](attributes/investment_round.md) | - |
| [reason](attributes/reason.md) | - |
