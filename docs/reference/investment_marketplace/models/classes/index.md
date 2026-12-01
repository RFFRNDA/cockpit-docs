# Classes (investment_marketplace.models)

| Class | Description |
| :--- | :--- |
| [FundingAdjustment](FundingAdjustment/index.md) | A signed amount counted into a campaign's funding total, and into its round's when it has one. |
| [InvestmentProject](InvestmentProject/index.md) | A funding campaign for one purchase order. |
| [InvestmentProjectQuerySet](InvestmentProjectQuerySet/index.md) | QuerySet khusus untuk `InvestmentProject` yang menyediakan anotasi total pendanaan dan filter berdasarkan `funding_stage`. |
| [InvestmentRound](InvestmentRound/index.md) | One tranche of a campaign. CLOSED is read from its investments and adjustments, not stored. |
| [Investor](Investor/index.md) | Model profil investor yang menyimpan relasi pengguna, mata uang wallet, status KYC, tipe investor, dan nama perusahaan. |
| [Package](Package/index.md) | A cost line of a campaign. Its status is read from the milestone payments linked to it. |
| [ProjectQA](ProjectQA/index.md) | A question on a campaign. Whoever answers speaks for the campaign's vendor, read from the campaign. |
