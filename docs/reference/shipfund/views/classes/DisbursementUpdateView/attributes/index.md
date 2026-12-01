# Attributes (DisbursementUpdateView)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [form_class](form_class.md) | - | Kelas formulir DisbursementForm yang dipakai untuk menyunting pengajuan pencairan. |
| [izin](izin.md) | - | Tuple scope izin yang merujuk pada izin DisbursementCreateView yaitu kemampuan.DISBURSEMENT_REQUEST. |
| [model](model.md) | - | Kelas model Disbursement yang disunting oleh view ini. |
| [queryset](queryset.md) | - | QuerySet Disbursement dengan select_related pada milestone__campaign dan milestone__diverifikasi_oleh. |
| [template_name](template_name.md) | - | Path template HTML 'shipfund/disbursement_form.html' untuk formulir penyuntingan pencairan. |
