# Attributes (ControlAccount)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [addition_idr](addition_idr.md) | - | DecimalField nilai penyesuaian penambahan anggaran baris IPP pada versi aktif dalam IDR. |
| [code](code.md) | - | CharField opsional kode baris IPP dari ERP. |
| [description](description.md) | - | CharField opsional uraian baris IPP dari ERP. |
| [erp_budget_id](erp_budget_id.md) | - | BigIntegerField opsional ID versi budget induk di ERP. |
| [erp_budget_line_id](erp_budget_line_id.md) | - | BigIntegerField opsional ID baris IPP (`budget_lines`) di ERP (kosong untuk wadah unallocated). |
| [erp_used_idr](erp_used_idr.md) | - | DecimalField nilai terpakai versi ERP untuk baris IPP dalam IDR. |
| [erp_wbs_id](erp_wbs_id.md) | - | BigIntegerField opsional ID node WBS (`project_task.id`) di ERP yang tertaut dengan akun kontrol ini. |
| [ipp_idr](ipp_idr.md) | - | DecimalField nilai anggaran awal IPP pada versi aktif dalam IDR. |
| [is_sample](is_sample.md) | `bool` | Sits on a WBS node a seeder made (`seed_budget_cash_demo`): no ERP record behind it to read. |
| [is_unallocated](is_unallocated.md) | `bool` | Property boolean yang bernilai `True` bila akun kontrol bukan baris IPP resmi (`kind != KIND_IPP_LINE`). |
| [kind](kind.md) | - | CharField pilihan jenis akun kontrol (`ipp_line`, `unallocated_wbs`, atau `unallocated_project`). |
| [KIND_CHOICES](KIND_CHOICES.md) | - | Daftar tuple pilihan `(kode, label)` jenis akun kontrol pada `ControlAccount`. |
| [KIND_IPP_LINE](KIND_IPP_LINE.md) | - | Konstanta `'ipp_line'` untuk akun kontrol yang mewakili satu baris IPP resmi. |
| [KIND_UNALLOCATED_PROJECT](KIND_UNALLOCATED_PROJECT.md) | - | Konstanta `'unallocated_project'` untuk wadah dokumen proyek tanpa WBS. |
| [KIND_UNALLOCATED_WBS](KIND_UNALLOCATED_WBS.md) | - | Konstanta `'unallocated_wbs'` untuk wadah dokumen ber-WBS yang belum terpetakan ke satu baris IPP. |
| [label](label.md) | `str` | Property yang membentuk label tampilan akun kontrol dari keterangan, WBS, atau jenis wadah unallocated-nya. |
| [objects](objects.md) | - | Manager default `ControlAccount` berbasis `GuardedQuerySet`. |
| [project](project.md) | - | ForeignKey (`CASCADE`) ke `pinishi.Project` pemilik akun kontrol ini. |
| [switched_idr](switched_idr.md) | - | DecimalField nilai pergeseran anggaran (`switched`) baris IPP pada versi aktif dalam IDR. |
| [synced_at](synced_at.md) | - | DateTimeField (`auto_now=True`) waktu sinkronisasi terakhir baris `ControlAccount`. |
