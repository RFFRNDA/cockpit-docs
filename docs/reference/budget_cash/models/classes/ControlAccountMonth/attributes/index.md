# Attributes (ControlAccountMonth)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [actual_idr](actual_idr.md) | - | DecimalField total nilai realisasi vendor bill ter-posting (dikurangi refund) pada bulan terkait dalam IDR. |
| [committed_idr](committed_idr.md) | - | DecimalField total nilai komitmen baris PO yang disetujui pada bulan terkait dalam IDR. |
| [control_account](control_account.md) | - | ForeignKey (`CASCADE`) ke `ControlAccount` pemilik agregat bulanan ini. |
| [month](month.md) | - | DateField tanggal hari pertama bulan agregasi komitmen dan realisasi. |
| [objects](objects.md) | - | Manager default `ControlAccountMonth` berbasis `GuardedQuerySet`. |
