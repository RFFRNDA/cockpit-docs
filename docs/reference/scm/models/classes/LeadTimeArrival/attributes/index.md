# Attributes (LeadTimeArrival)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [country](country.md) | - | Nama negara asal vendor dari PO terkait, atau kosong jika PO tidak ditemukan. |
| [days](days.md) | - | Durasi dalam hari dari tanggal PO hingga material tiba di PAL. |
| [erp_id](erp_id.md) | - | ID baris Material Progress pada sistem ERP sumber. |
| [incoterm](incoterm.md) | - | Kode incoterm dari PO terkait, atau kosong jika PO tidak ditemukan. |
| [lead_class](lead_class.md) | - | Kelas lead time dari kedatangan work group ini sesuai `LeadClass`. |
| [name](name.md) | - | Nama work group material sebagaimana tercatat di ERP. |
| [objects](objects.md) | - | Manager model berbasis `GuardedQuerySet` untuk kueri `LeadTimeArrival`. |
| [project_code](project_code.md) | - | Kode proyek kapal pemilik work group terkait. |
| [swbs_group](swbs_group.md) | - | Nama akar simpul WBS pada IM4 yang menaungi work group ini. |
| [vendor](vendor.md) | - | Nama vendor dari PO yang dirujuk work group, atau kosong jika tidak ditemukan. |
