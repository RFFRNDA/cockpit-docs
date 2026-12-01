# investment_marketplace.models

Model dan helper query untuk campaign pendanaan, investment round, penyesuaian dana, package biaya, profil investor, dan tanya jawab.

## Definition

- **Type:** Module
- **Module:** Investment Marketplace
- **Namespace:** `investment_marketplace.models`

## Classes

| Class | Description |
| :--- | :--- |
| [FundingAdjustment](classes/FundingAdjustment/index.md) | A signed amount counted into a campaign's funding total, and into its round's when it has one. |
| [InvestmentProject](classes/InvestmentProject/index.md) | A funding campaign for one purchase order. |
| [InvestmentProjectQuerySet](classes/InvestmentProjectQuerySet/index.md) | QuerySet khusus untuk `InvestmentProject` yang menyediakan anotasi total pendanaan dan filter berdasarkan `funding_stage`. |
| [InvestmentRound](classes/InvestmentRound/index.md) | One tranche of a campaign. CLOSED is read from its investments and adjustments, not stored. |
| [Investor](classes/Investor/index.md) | Model profil investor yang menyimpan relasi pengguna, mata uang wallet, status KYC, tipe investor, dan nama perusahaan. |
| [Package](classes/Package/index.md) | A cost line of a campaign. Its status is read from the milestone payments linked to it. |
| [ProjectQA](classes/ProjectQA/index.md) | A question on a campaign. Whoever answers speaks for the campaign's vendor, read from the campaign. |

## Functions

| Function | Description |
| :--- | :--- |
| [amount_total_by](functions/amount_total_by.md) | Subquery: total `amount` of the `rows` whose `link` points at the outer row, zero when none do. |
| [purchase_order_amount](functions/purchase_order_amount.md) | Total value of a PO: required quantity x final unit price. |
| [sum_amount](functions/sum_amount.md) | Total `amount` of a queryset, zero when it is empty. |

## Attributes

| Attribute | Description |
| :--- | :--- |
| [MONEY](attributes/MONEY.md) | Definisi field Django `DecimalField(max_digits=15, decimal_places=2)` sebagai tipe output standar perhitungan nominal uang. |
| [ZERO](attributes/ZERO.md) | Konstanta `Decimal('0.00')` sebagai nilai nol standar perhitungan moneter. |
