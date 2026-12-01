# Classes (shipfund.views)

| Class | Description |
| :--- | :--- |
| [CampaignCancelView](CampaignCancelView/index.md) | Admin membatalkan campaign, dan dana investornya diinstruksikan pulang. |
| [CampaignCreateView](CampaignCreateView/index.md) | Turunan CampaignFormView untuk membuat campaign pendanaan baru beserta skema imbal hasil dan rekening escrow-nya. |
| [CampaignDetailView](CampaignDetailView/index.md) | DetailView untuk menampilkan halaman detail satu campaign beserta simulasi skenario imbal hasil, jadwal, milestone, pencairan, dan dokumennya. |
| [CampaignFormView](CampaignFormView/index.md) | Menerbitkan campaign, atau menyuntingnya. |
| [CampaignReviewView](CampaignReviewView/index.md) | Admin menyetujui atau menolak satu campaign. |
| [CampaignSubmitView](CampaignSubmitView/index.md) | Project owner mengajukan campaign draft ke meja admin. |
| [CampaignUpdateView](CampaignUpdateView/index.md) | Turunan CampaignFormView untuk menyunting data campaign dan skema imbal hasil yang sudah ada. |
| [CatalogView](CatalogView/index.md) | ListView untuk menampilkan katalog penawaran campaign yang sudah lolos peninjauan beserta ringkasan pendanaan dan filter tipe skema. |
| [DisbursementApproveView](DisbursementApproveView/index.md) | Admin menyetujui satu pengajuan pencairan. |
| [DisbursementCreateView](DisbursementCreateView/index.md) | Mengajukan pencairan dana atas satu milestone yang sudah lolos. |
| [DisbursementRejectView](DisbursementRejectView/index.md) | Admin rejects one disbursement request, with a required reason. |
| [DisbursementUpdateView](DisbursementUpdateView/index.md) | Correct a disbursement request the admin has not approved yet. |
| [DisburseView](DisburseView/index.md) | Meminta kustodian mencairkan dana atas satu milestone yang lolos surveyor. |
| [DocumentDeleteView](DocumentDeleteView/index.md) | Menghapus satu bukti yang belum sampai ke surveyor, berikut berkasnya. |
| [DocumentUpdateView](DocumentUpdateView/index.md) | Membetulkan satu bukti yang belum sampai ke surveyor: judulnya, berkasnya. |
| [DocumentUploadView](DocumentUploadView/index.md) | Unggah satu berkas ke tempat yang membuktikannya. |
| [EscrowSimulatorView](EscrowSimulatorView/index.md) | Memicu kabar kustodian dari layar, untuk hari demo. |
| [EscrowWebhookView](EscrowWebhookView/index.md) | Kabar dari kustodian: setoran mendarat, instruksi dieksekusi, atau ditolak. |
| [FundEscrowView](FundEscrowView/index.md) | Mengumumkan dana dari PT PAL yang akan mengisi rekening escrow campaign. |
| [IssuerView](IssuerView/index.md) | Sisi PT PAL: dana yang masuk, pencairan, dan kewajiban ke investor. |
| [KycView](KycView/index.md) | Admin menetapkan status KYC seorang investor. |
| [MarkPaidView](MarkPaidView/index.md) | Meminta kustodian membayarkan satu kewajiban ke investor. |
| [MilestonePlanView](MilestonePlanView/index.md) | Project owner merencanakan satu tahap fisik pada campaign miliknya. |
| [MilestoneProgresView](MilestoneProgresView/index.md) | Orang produksi memperbarui kemajuan satu tahap, lalu mengajukannya. |
| [MilestoneReorderView](MilestoneReorderView/index.md) | Menukar sebuah tahap dengan tetangganya di daftar. |
| [MilestoneUpdateView](MilestoneUpdateView/index.md) | Membetulkan rencana satu tahap: namanya, bobotnya, tanggalnya. |
| [MilestoneVerifyView](MilestoneVerifyView/index.md) | Surveyor memeriksa satu tahap, lalu meloloskan atau menolaknya. |
| [NotificationListView](NotificationListView/index.md) | Kotak pemberitahuan milik user yang sedang login. |
| [NotificationReadView](NotificationReadView/index.md) | Tandai satu pemberitahuan terbaca, lalu ikuti tautannya. |
| [PayoutAccountView](PayoutAccountView/index.md) | Investor mengisi rekening tujuan imbal hasil dan pokoknya. |
| [PersonaSwitchView](PersonaSwitchView/index.md) | Berpindah persona saat demo. Tidak ada di produk. |
| [PlaceFundsView](PlaceFundsView/index.md) | Investor menempatkan dana di satu campaign. |
| [PortfolioView](PortfolioView/index.md) | Portofolio satu investor: penempatan dananya, jadwal, dan yang diterima. |
| [RegisterView](RegisterView/index.md) | Pendaftaran investor. |
| [ReviewQueueView](ReviewQueueView/index.md) | Empat antrean yang menunggu keputusan, semuanya di satu halaman. |
