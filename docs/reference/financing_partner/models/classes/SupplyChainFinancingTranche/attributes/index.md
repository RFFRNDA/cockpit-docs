# Attributes (SupplyChainFinancingTranche)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [created_at](created_at.md) | - | Timestamp waktu pembuatan catatan tranche pembiayaan secara otomatis. |
| [currency](currency.md) | - | Kode mata uang tiga huruf untuk tranche pembiayaan dengan nilai bawaan 'IDR'. |
| [DRAWING_STATUSES](DRAWING_STATUSES.md) | - | Tuple status tranche yang masih menarik headroom fasilitas (`REQUESTED`, `RISK_APPROVED`, `DISBURSED`). |
| [facility](facility.md) | - | Relasi ForeignKey ke `ProjectFinancingFacility` sumber pendanaan tranche. |
| [FINANCE_STATUS_CHOICES](FINANCE_STATUS_CHOICES.md) | - | Daftar pilihan status siklus hidup tranche (`REQUESTED`, `RISK_APPROVED`, `DISBURSED`, `SETTLED_BY_YARD`, `DEFAULTED`). |
| [FINANCE_TYPE_CHOICES](FINANCE_TYPE_CHOICES.md) | - | Daftar pilihan jenis instrumen pembiayaan tranche (`FACTORING`, `LETTER_OF_CREDIT`, `ESCROW_MILESTONE`). |
| [financing_type](financing_type.md) | - | Jenis pembiayaan tranche berdasarkan `FINANCE_TYPE_CHOICES` dengan nilai bawaan 'FACTORING'. |
| [funding_amount](funding_amount.md) | - | Nominal dana tranche dalam nilai desimal non-negatif. |
| [price_deal](price_deal.md) | - | Relasi OneToOne opsional ke `scm.models.PriceDeal` yang dibiayai dengan proteksi PROTECT. |
| [purchase_order](purchase_order.md) | - | Relasi OneToOne opsional ke PO (`scm.models.PurchaseOrderIssue`) yang terkait dengan proteksi PROTECT. |
| [scm_requirement](scm_requirement.md) | - | Relasi OneToOne ke `scm.models.SCMProjectRequirement` untuk pengadaan komponen terkait dengan proteksi PROTECT. |
| [status](status.md) | - | Status transaksi tranche saat ini berdasarkan `FINANCE_STATUS_CHOICES` dengan nilai bawaan 'REQUESTED'. |
| [vendor_disbursement_date](vendor_disbursement_date.md) | - | Tanggal opsional saat bank melakukan Disbursement dana ke vendor. |
| [yard_maturity_date](yard_maturity_date.md) | - | Tanggal jatuh tempo pelunasan tranche oleh yard kepada lembaga keuangan. |
