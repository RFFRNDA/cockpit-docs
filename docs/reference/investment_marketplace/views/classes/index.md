# Classes (investment_marketplace.views)

| Class | Description |
| :--- | :--- |
| [AnswerQuestionView](AnswerQuestionView/index.md) | View POST untuk menyimpan teks jawaban pada entri `ProjectQA` suatu campaign. |
| [AskQuestionView](AskQuestionView/index.md) | View POST untuk membuat entri pertanyaan `ProjectQA` baru pada suatu campaign. |
| [CampaignAdminListView](CampaignAdminListView/index.md) | ListView admin untuk menampilkan daftar seluruh campaign `InvestmentProject` beserta total pendanaan teranotasi. |
| [CampaignCreateView](CampaignCreateView/index.md) | CreateView admin untuk membuat campaign `InvestmentProject` baru. |
| [CampaignDeleteView](CampaignDeleteView/index.md) | DeleteView admin dengan `RefuseProtectedDeleteMixin` untuk menghapus `InvestmentProject` atau menolak penghapusan jika masih direferensikan oleh relasi terproteksi. |
| [CampaignDetailView](CampaignDetailView/index.md) | DetailView yang menampilkan rincian satu campaign `InvestmentProject` beserta round, package, Escrow, penilaian risiko, saran AI, dan tanya jawab. |
| [CampaignUpdateView](CampaignUpdateView/index.md) | UpdateView admin untuk menyunting data dan status campaign `InvestmentProject`. |
| [ChangeSimulatedInvestorView](ChangeSimulatedInvestorView/index.md) | View untuk mengganti profil `Investor` simulasi yang disimpan pada session. |
| [InvestActionView](InvestActionView/index.md) | Invest from the simulated investor's wallet into a campaign. |
| [InvestorAdminListView](InvestorAdminListView/index.md) | ListView admin untuk menampilkan daftar seluruh profil `Investor`. |
| [InvestorCreateView](InvestorCreateView/index.md) | CreateView admin untuk membuat profil `Investor` baru. |
| [InvestorDeleteView](InvestorDeleteView/index.md) | DeleteView admin dengan `RefuseProtectedDeleteMixin` untuk menghapus `Investor` atau menolak penghapusan jika masih memiliki relasi terproteksi. |
| [InvestorUpdateView](InvestorUpdateView/index.md) | UpdateView admin untuk menyunting profil dan `kyc_status` milik `Investor`. |
| [MarketplaceDashboardView](MarketplaceDashboardView/index.md) | ListView Marketplace yang menampilkan daftar campaign `InvestmentProject` beserta filter status, risiko, pencarian teks, dan statistik pendanaan. |
