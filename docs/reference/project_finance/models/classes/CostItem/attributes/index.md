# Attributes (CostItem)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [actual](actual.md) | - | DecimalField total biaya aktual (`actual_quantity * cost_per_unit`) yang dihitung ulang saat `save()`. |
| [actual_progress](actual_progress.md) | - | Property persentase progres aktual berdasarkan bobot kumulatif hingga `actual_step`. |
| [actual_quantity](actual_quantity.md) | - | DecimalField kuantitas aktual yang telah terealisasi (default `0.00`). |
| [actual_step](actual_step.md) | - | ForeignKey opsional (`PROTECT`) ke `WorkflowNode` tahapan aktual terkini item biaya. |
| [cash_bridge_classification](cash_bridge_classification.md) | - | CharField pilihan klasifikasi arus kas (`inflow` atau `outflow`), otomatis diisi `'outflow'` bila kosong saat `save()`. |
| [cost_per_unit](cost_per_unit.md) | - | DecimalField biaya satuan per unit item anggaran (default `0.00`). |
| [name](name.md) | - | Property `_own_or_plan` yang membaca atau menulis `name_override` dengan fallback ke `purchasing_plan.material`. |
| [name_override](name_override.md) | - | CharField opsional nama item anggaran yang diketik langsung pada item (`db_column='name'`). |
| [pillar](pillar.md) | - | CharField pilihan `PillarType` untuk kategori pilar biaya item. |
| [pillar_class](pillar_class.md) | - | CharField opsional sub-klasifikasi di bawah pilar biaya (misalnya `MAIN_ENGINE`). |
| [pl_classification](pl_classification.md) | - | CharField pilihan klasifikasi laba rugi (`revenue`, `cogs`, `opex`, atau `interest`). |
| [planned](planned.md) | - | DecimalField total anggaran rencana (`quantity * cost_per_unit`) yang dihitung ulang saat `save()`. |
| [planned_progress](planned_progress.md) | - | Property persentase progres rencana saat ini berdasarkan bobot kumulatif hingga `planned_step`. |
| [planned_step](planned_step.md) | - | Property yang mengembalikan `planned_step_override` jika ada, atau node rencana hari ini via `planned_step_at`. |
| [planned_step_override](planned_step_override.md) | - | ForeignKey opsional (`SET_NULL`) ke `WorkflowNode` untuk menetapkan tahap rencana secara manual. |
| [procurement_start](procurement_start.md) | - | Property `_own_or_plan` yang membaca atau menulis `procurement_start_override` dengan fallback ke `purchasing_plan.procurement_start`. |
| [procurement_start_override](procurement_start_override.md) | - | DateField opsional tanggal mulai pengadaan pada item (`db_column='procurement_start'`). |
| [project](project.md) | - | ForeignKey (`CASCADE`) ke `pinishi.Project` pemilik item anggaran ini. |
| [purchasing_plan](purchasing_plan.md) | - | ForeignKey opsional (`SET_NULL`) ke `pinishi.PurchasingPlan` sebagai sumber nilai fallback item. |
| [quantity](quantity.md) | - | DecimalField kuantitas rencana item anggaran (default `1.00`). |
| [sequence_used_target_date](sequence_used_target_date.md) | - | Property `_own_or_plan` yang membaca atau menulis `sequence_used_target_date_override` dengan fallback ke rencana pembelian. |
| [sequence_used_target_date_override](sequence_used_target_date_override.md) | - | DateField opsional tanggal target pemakaian material yang ditetapkan pada item. |
| [sequence_used_target_event](sequence_used_target_event.md) | - | Property `_own_or_plan` yang membaca atau menulis `sequence_used_target_event_override` dengan fallback ke rencana pembelian. |
| [sequence_used_target_event_override](sequence_used_target_event_override.md) | - | CharField opsional nama event target pemakaian material yang ditetapkan pada item. |
| [stage](stage.md) | - | Property yang mengembalikan `actual_step.stage` atau nama node jika kosong, atau string kosong bila `actual_step` kosong. |
| [wbs_element](wbs_element.md) | - | ForeignKey opsional (`SET_NULL`) ke `WBSNode` tempat item anggaran ini ditautkan. |
