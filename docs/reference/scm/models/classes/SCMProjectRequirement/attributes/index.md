# Attributes (SCMProjectRequirement)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [component](component.md) | - | Relasi ForeignKey ke komponen `MaterialCatalog` yang dibutuhkan proyek. |
| [dynamic_order_deadline](dynamic_order_deadline.md) | - | Calculates the exact date a PO must be placed based on the selected vendor's lead time and the target engineering schedule. |
| [lead_time_drift_warning](lead_time_drift_warning.md) | - | True if the current date is past or equal to the dynamic_order_deadline. |
| [project](project.md) | - | Relasi ForeignKey ke `pinishi.Project` pemilik kebutuhan material. |
| [purchasing_plan_track](purchasing_plan_track.md) | - | Relasi OneToOneField opsional ke baris `pinishi.PurchasingPlan` terkait. |
| [quantity_required](quantity_required.md) | - | Jumlah kebutuhan komponen pada alokasi proyek terkait. |
| [selected_vendor_route](selected_vendor_route.md) | - | Relasi ForeignKey opsional ke rute `VendorCandidateMatrix` yang dipilih yard. |
| [status](status.md) | - | Status alur pengadaan kebutuhan material sesuai `STATUS_CHOICES`. |
| [STATUS_CHOICES](STATUS_CHOICES.md) | - | Daftar pilihan status tahapan pengadaan untuk `SCMProjectRequirement`. |
| [target_arrival_date](target_arrival_date.md) | - | Tanggal target kedatangan material di galangan. |
| [wbs_task](wbs_task.md) | - | Relasi ForeignKey opsional ke `pinishi.TaskRegister` yang membutuhkan komponen ini. |
