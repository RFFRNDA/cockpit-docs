# investment_marketplace.views

View Marketplace untuk dashboard campaign, detail campaign, aksi investasi, tanya jawab, CRUD admin campaign dan investor, serta simulasi investor.

## Definition

- **Type:** Module
- **Module:** Investment Marketplace
- **Namespace:** `investment_marketplace.views`

## Classes

| Class | Description |
| :--- | :--- |
| [AnswerQuestionView](classes/AnswerQuestionView/index.md) | View POST untuk menyimpan teks jawaban pada entri `ProjectQA` suatu campaign. |
| [AskQuestionView](classes/AskQuestionView/index.md) | View POST untuk membuat entri pertanyaan `ProjectQA` baru pada suatu campaign. |
| [CampaignAdminListView](classes/CampaignAdminListView/index.md) | ListView admin untuk menampilkan daftar seluruh campaign `InvestmentProject` beserta total pendanaan teranotasi. |
| [CampaignCreateView](classes/CampaignCreateView/index.md) | CreateView admin untuk membuat campaign `InvestmentProject` baru. |
| [CampaignDeleteView](classes/CampaignDeleteView/index.md) | DeleteView admin dengan `RefuseProtectedDeleteMixin` untuk menghapus `InvestmentProject` atau menolak penghapusan jika masih direferensikan oleh relasi terproteksi. |
| [CampaignDetailView](classes/CampaignDetailView/index.md) | DetailView yang menampilkan rincian satu campaign `InvestmentProject` beserta round, package, Escrow, penilaian risiko, saran AI, dan tanya jawab. |
| [CampaignUpdateView](classes/CampaignUpdateView/index.md) | UpdateView admin untuk menyunting data dan status campaign `InvestmentProject`. |
| [ChangeSimulatedInvestorView](classes/ChangeSimulatedInvestorView/index.md) | View untuk mengganti profil `Investor` simulasi yang disimpan pada session. |
| [InvestActionView](classes/InvestActionView/index.md) | Invest from the simulated investor's wallet into a campaign. |
| [InvestorAdminListView](classes/InvestorAdminListView/index.md) | ListView admin untuk menampilkan daftar seluruh profil `Investor`. |
| [InvestorCreateView](classes/InvestorCreateView/index.md) | CreateView admin untuk membuat profil `Investor` baru. |
| [InvestorDeleteView](classes/InvestorDeleteView/index.md) | DeleteView admin dengan `RefuseProtectedDeleteMixin` untuk menghapus `Investor` atau menolak penghapusan jika masih memiliki relasi terproteksi. |
| [InvestorUpdateView](classes/InvestorUpdateView/index.md) | UpdateView admin untuk menyunting profil dan `kyc_status` milik `Investor`. |
| [MarketplaceDashboardView](classes/MarketplaceDashboardView/index.md) | ListView Marketplace yang menampilkan daftar campaign `InvestmentProject` beserta filter status, risiko, pencarian teks, dan statistik pendanaan. |

## Functions

| Function | Description |
| :--- | :--- |
| [get_current_investor](functions/get_current_investor.md) | Mengambil profil `Investor` dari session `simulated_investor_id`, atau fallback ke user `alice_investor` maupun record `Investor` pertama. |
| [get_purchase_orders](functions/get_purchase_orders.md) | Endpoint JSON terotorisasi yang mengembalikan daftar PO milik proyek beserta penanda `taken` untuk PO yang sudah tertaut ke campaign. |
