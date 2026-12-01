# Attributes (ProjectFinancingFacility)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [facility_expiry_date](facility_expiry_date.md) | - | Tanggal berakhirnya masa berlaku fasilitas kredit proyek. |
| [facility_start_date](facility_start_date.md) | - | Tanggal mulai berlakunya fasilitas kredit proyek. |
| [financial_institution](financial_institution.md) | - | Relasi ForeignKey ke FinancialInstitution penyedia fasilitas kredit dengan proteksi PROTECT. |
| [interest_rate_per_annum](interest_rate_per_annum.md) | - | Suku bunga tahunan fasilitas dalam persen. |
| [project](project.md) | - | Relasi OneToOne ke `pinishi.models.Project` yang menerima alokasi fasilitas kredit. |
| [remaining_headroom](remaining_headroom.md) | - | Properti yang menghitung sisa headroom fasilitas dari `total_approved_limit` dikurangi `utilized_amount` dengan batas minimum 0. |
| [total_approved_limit](total_approved_limit.md) | - | Total plafon kredit yang disetujui untuk fasilitas proyek dalam nilai desimal non-negatif. |
| [utilized_amount](utilized_amount.md) | - | Funding of the tranches still drawing on the line; settled and rejected ones gave it back. |
