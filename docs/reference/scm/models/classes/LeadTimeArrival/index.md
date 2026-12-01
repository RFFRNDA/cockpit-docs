# LeadTimeArrival

One work group the ERP saw arrive: a row its class's `LeadTime` is taken over, with who sold it and from where.

## Definition

- **Type:** Class
- **Namespace:** `scm.models`
- **Bases:** `models.Model`

```python
class LeadTimeArrival
```

## Remarks

Rewritten with `LeadTime` on every ETL run, so a page's material detail always adds up to the class figure.
Vendor, country and incoterm come from the PO the work group names; they stay empty when that PO is not found.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [country](attributes/country.md) | Nama negara asal vendor dari PO terkait, atau kosong jika PO tidak ditemukan. |
| [days](attributes/days.md) | Durasi dalam hari dari tanggal PO hingga material tiba di PAL. |
| [erp_id](attributes/erp_id.md) | ID baris Material Progress pada sistem ERP sumber. |
| [incoterm](attributes/incoterm.md) | Kode incoterm dari PO terkait, atau kosong jika PO tidak ditemukan. |
| [lead_class](attributes/lead_class.md) | Kelas lead time dari kedatangan work group ini sesuai `LeadClass`. |
| [name](attributes/name.md) | Nama work group material sebagaimana tercatat di ERP. |
| [objects](attributes/objects.md) | Manager model berbasis `GuardedQuerySet` untuk kueri `LeadTimeArrival`. |
| [project_code](attributes/project_code.md) | Kode proyek kapal pemilik work group terkait. |
| [swbs_group](attributes/swbs_group.md) | Nama akar simpul WBS pada IM4 yang menaungi work group ini. |
| [vendor](attributes/vendor.md) | Nama vendor dari PO yang dirujuk work group, atau kosong jika tidak ditemukan. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |
