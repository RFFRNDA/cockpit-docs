# ProjectFinancingFacility

Binds the Yard, a Project, and a Bank into an allocated, ring-fenced credit line.

## Definition

- **Type:** Class
- **Namespace:** `financing_partner.models`
- **Bases:** `models.Model`

```python
class ProjectFinancingFacility
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [facility_expiry_date](attributes/facility_expiry_date.md) | Tanggal berakhirnya masa berlaku fasilitas kredit proyek. |
| [facility_start_date](attributes/facility_start_date.md) | Tanggal mulai berlakunya fasilitas kredit proyek. |
| [financial_institution](attributes/financial_institution.md) | Relasi ForeignKey ke FinancialInstitution penyedia fasilitas kredit dengan proteksi PROTECT. |
| [interest_rate_per_annum](attributes/interest_rate_per_annum.md) | Suku bunga tahunan fasilitas dalam persen. |
| [project](attributes/project.md) | Relasi OneToOne ke `pinishi.models.Project` yang menerima alokasi fasilitas kredit. |
| [remaining_headroom](attributes/remaining_headroom.md) | Properti yang menghitung sisa headroom fasilitas dari `total_approved_limit` dikurangi `utilized_amount` dengan batas minimum 0. |
| [total_approved_limit](attributes/total_approved_limit.md) | Total plafon kredit yang disetujui untuk fasilitas proyek dalam nilai desimal non-negatif. |
| [utilized_amount](attributes/utilized_amount.md) | Funding of the tranches still drawing on the line; settled and rejected ones gave it back. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Metadata Django model `ProjectFinancingFacility` yang menetapkan `verbose_name` dan `verbose_name_plural`. |
