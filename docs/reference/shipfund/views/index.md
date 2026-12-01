# shipfund.views

Halaman ShipFund.

## Definition

- **Type:** Module
- **Module:** Shipfund
- **Namespace:** `shipfund.views`

## Remarks

View di sini sengaja tipis: tidak ada satu pun rumus imbal hasil yang ditulis
ulang di berkas ini. Semuanya lewat `calculations`, yang ditest terpisah. Yang
dikerjakan view cuma mengambil parameter, memanggilnya, dan menyerahkan
hasilnya ke template.

## Classes

| Class | Description |
| :--- | :--- |
| [CampaignCancelView](classes/CampaignCancelView/index.md) | Admin membatalkan campaign, dan dana investornya diinstruksikan pulang. |
| [CampaignCreateView](classes/CampaignCreateView/index.md) | Turunan CampaignFormView untuk membuat campaign pendanaan baru beserta skema imbal hasil dan rekening escrow-nya. |
| [CampaignDetailView](classes/CampaignDetailView/index.md) | DetailView untuk menampilkan halaman detail satu campaign beserta simulasi skenario imbal hasil, jadwal, milestone, pencairan, dan dokumennya. |
| [CampaignFormView](classes/CampaignFormView/index.md) | Menerbitkan campaign, atau menyuntingnya. |
| [CampaignReviewView](classes/CampaignReviewView/index.md) | Admin menyetujui atau menolak satu campaign. |
| [CampaignSubmitView](classes/CampaignSubmitView/index.md) | Project owner mengajukan campaign draft ke meja admin. |
| [CampaignUpdateView](classes/CampaignUpdateView/index.md) | Turunan CampaignFormView untuk menyunting data campaign dan skema imbal hasil yang sudah ada. |
| [CatalogView](classes/CatalogView/index.md) | ListView untuk menampilkan katalog penawaran campaign yang sudah lolos peninjauan beserta ringkasan pendanaan dan filter tipe skema. |
| [DisbursementApproveView](classes/DisbursementApproveView/index.md) | Admin menyetujui satu pengajuan pencairan. |
| [DisbursementCreateView](classes/DisbursementCreateView/index.md) | Mengajukan pencairan dana atas satu milestone yang sudah lolos. |
| [DisbursementRejectView](classes/DisbursementRejectView/index.md) | Admin rejects one disbursement request, with a required reason. |
| [DisbursementUpdateView](classes/DisbursementUpdateView/index.md) | Correct a disbursement request the admin has not approved yet. |
| [DisburseView](classes/DisburseView/index.md) | Meminta kustodian mencairkan dana atas satu milestone yang lolos surveyor. |
| [DocumentDeleteView](classes/DocumentDeleteView/index.md) | Menghapus satu bukti yang belum sampai ke surveyor, berikut berkasnya. |
| [DocumentUpdateView](classes/DocumentUpdateView/index.md) | Membetulkan satu bukti yang belum sampai ke surveyor: judulnya, berkasnya. |
| [DocumentUploadView](classes/DocumentUploadView/index.md) | Unggah satu berkas ke tempat yang membuktikannya. |
| [EscrowSimulatorView](classes/EscrowSimulatorView/index.md) | Memicu kabar kustodian dari layar, untuk hari demo. |
| [EscrowWebhookView](classes/EscrowWebhookView/index.md) | Kabar dari kustodian: setoran mendarat, instruksi dieksekusi, atau ditolak. |
| [FundEscrowView](classes/FundEscrowView/index.md) | Mengumumkan dana dari PT PAL yang akan mengisi rekening escrow campaign. |
| [IssuerView](classes/IssuerView/index.md) | Sisi PT PAL: dana yang masuk, pencairan, dan kewajiban ke investor. |
| [KycView](classes/KycView/index.md) | Admin menetapkan status KYC seorang investor. |
| [MarkPaidView](classes/MarkPaidView/index.md) | Meminta kustodian membayarkan satu kewajiban ke investor. |
| [MilestonePlanView](classes/MilestonePlanView/index.md) | Project owner merencanakan satu tahap fisik pada campaign miliknya. |
| [MilestoneProgresView](classes/MilestoneProgresView/index.md) | Orang produksi memperbarui kemajuan satu tahap, lalu mengajukannya. |
| [MilestoneReorderView](classes/MilestoneReorderView/index.md) | Menukar sebuah tahap dengan tetangganya di daftar. |
| [MilestoneUpdateView](classes/MilestoneUpdateView/index.md) | Membetulkan rencana satu tahap: namanya, bobotnya, tanggalnya. |
| [MilestoneVerifyView](classes/MilestoneVerifyView/index.md) | Surveyor memeriksa satu tahap, lalu meloloskan atau menolaknya. |
| [NotificationListView](classes/NotificationListView/index.md) | Kotak pemberitahuan milik user yang sedang login. |
| [NotificationReadView](classes/NotificationReadView/index.md) | Tandai satu pemberitahuan terbaca, lalu ikuti tautannya. |
| [PayoutAccountView](classes/PayoutAccountView/index.md) | Investor mengisi rekening tujuan imbal hasil dan pokoknya. |
| [PersonaSwitchView](classes/PersonaSwitchView/index.md) | Berpindah persona saat demo. Tidak ada di produk. |
| [PlaceFundsView](classes/PlaceFundsView/index.md) | Investor menempatkan dana di satu campaign. |
| [PortfolioView](classes/PortfolioView/index.md) | Portofolio satu investor: penempatan dananya, jadwal, dan yang diterima. |
| [RegisterView](classes/RegisterView/index.md) | Pendaftaran investor. |
| [ReviewQueueView](classes/ReviewQueueView/index.md) | Empat antrean yang menunggu keputusan, semuanya di satu halaman. |

## Functions

| Function | Description |
| :--- | :--- |
| [boleh_membereskan](functions/boleh_membereskan.md) | `pelaku` yang membereskan berkas berkategori itu? |
| [bukti_yang_boleh_dibereskan](functions/bukti_yang_boleh_dibereskan.md) | Dokumen `pk`, hanya kalau sudut pandang ini masih boleh membereskannya. |
| [investor_saat_ini](functions/investor_saat_ini.md) | Investor yang sedang dilihat halaman ini. |
| [kembali_ke](functions/kembali_ke.md) | Alamat tujuan sesudah sebuah POST, hanya kalau ia masih di situs ini. |

## Attributes

| Attribute | Description |
| :--- | :--- |
| [JANGKAR_MILESTONE](attributes/JANGKAR_MILESTONE.md) | String jangkar URL '#milestone' agar redirect setelah aksi rencana tahap mendarat langsung pada bagian daftar milestone. |
| [REJECTION_NEEDS_NOTE](attributes/REJECTION_NEEDS_NOTE.md) | Pesan galat terjemahan yang ditampilkan saat penolakan campaign dikirim tanpa menyertakan catatan alasan. |
