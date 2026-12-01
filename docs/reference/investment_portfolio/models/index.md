# investment_portfolio.models

Model Django untuk pencatatan investasi, mutasi ledger wallet melalui WalletEntry, dan dividen investor.

## Definition

- **Type:** Module
- **Module:** Investment Portfolio
- **Namespace:** `investment_portfolio.models`

## Classes

| Class | Description |
| :--- | :--- |
| [Dividend](classes/Dividend/index.md) | Model yang mencatat pembagian dividen untuk satu `Investor` dari suatu `InvestmentProject`. |
| [Investment](classes/Investment/index.md) | Model yang mencatat satu transaksi penempatan dana investor ke suatu `InvestmentProject` dan opsional ke `InvestmentRound`. |
| [WalletEntry](classes/WalletEntry/index.md) | One movement of an investor's wallet; the balance is the sum of the rows. |
