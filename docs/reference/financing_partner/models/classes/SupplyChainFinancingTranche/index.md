# SupplyChainFinancingTranche

Individual transactional funding items. Tracks factoring or L/C drawdowns for a single component procurement track.

## Definition

- **Type:** Class
- **Namespace:** `financing_partner.models`
- **Bases:** `models.Model`

```python
class SupplyChainFinancingTranche
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [created_at](attributes/created_at.md) | Timestamp waktu pembuatan catatan tranche pembiayaan secara otomatis. |
| [currency](attributes/currency.md) | Kode mata uang tiga huruf untuk tranche pembiayaan dengan nilai bawaan 'IDR'. |
| [DRAWING_STATUSES](attributes/DRAWING_STATUSES.md) | Tuple status tranche yang masih menarik headroom fasilitas (`REQUESTED`, `RISK_APPROVED`, `DISBURSED`). |
| [facility](attributes/facility.md) | Relasi ForeignKey ke `ProjectFinancingFacility` sumber pendanaan tranche. |
| [FINANCE_STATUS_CHOICES](attributes/FINANCE_STATUS_CHOICES.md) | Daftar pilihan status siklus hidup tranche (`REQUESTED`, `RISK_APPROVED`, `DISBURSED`, `SETTLED_BY_YARD`, `DEFAULTED`). |
| [FINANCE_TYPE_CHOICES](attributes/FINANCE_TYPE_CHOICES.md) | Daftar pilihan jenis instrumen pembiayaan tranche (`FACTORING`, `LETTER_OF_CREDIT`, `ESCROW_MILESTONE`). |
| [financing_type](attributes/financing_type.md) | Jenis pembiayaan tranche berdasarkan `FINANCE_TYPE_CHOICES` dengan nilai bawaan 'FACTORING'. |
| [funding_amount](attributes/funding_amount.md) | Nominal dana tranche dalam nilai desimal non-negatif. |
| [price_deal](attributes/price_deal.md) | Relasi OneToOne opsional ke `scm.models.PriceDeal` yang dibiayai dengan proteksi PROTECT. |
| [purchase_order](attributes/purchase_order.md) | Relasi OneToOne opsional ke PO (`scm.models.PurchaseOrderIssue`) yang terkait dengan proteksi PROTECT. |
| [scm_requirement](attributes/scm_requirement.md) | Relasi OneToOne ke `scm.models.SCMProjectRequirement` untuk pengadaan komponen terkait dengan proteksi PROTECT. |
| [status](attributes/status.md) | Status transaksi tranche saat ini berdasarkan `FINANCE_STATUS_CHOICES` dengan nilai bawaan 'REQUESTED'. |
| [vendor_disbursement_date](attributes/vendor_disbursement_date.md) | Tanggal opsional saat bank melakukan Disbursement dana ke vendor. |
| [yard_maturity_date](attributes/yard_maturity_date.md) | Tanggal jatuh tempo pelunasan tranche oleh yard kepada lembaga keuangan. |

## Methods

| Method | Description |
| :--- | :--- |
| [clean](methods/clean.md) | Memvalidasi kesamaan proyek dan kebutuhan antara `facility`, `price_deal`, `purchase_order`, dan `scm_requirement`, serta memastikan `funding_amount` tidak melebihi `remaining_headroom` saat pembuatan baru. |
| [save](methods/save.md) | Mengisi otomatis `funding_amount`, `currency`, dan `yard_maturity_date` bila kosong, lalu mengunci `ProjectFinancingFacility` saat pembuatan baru dan menjalankan `full_clean()` sebelum menyimpan dalam transaksi atomik. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Metadata Django model `SupplyChainFinancingTranche` yang menetapkan `verbose_name` dan `verbose_name_plural`. |
