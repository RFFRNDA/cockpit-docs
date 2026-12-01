# Methods (CostItem)

| Method | Description |
| :--- | :--- |
| [calculate_planned_progress_at_date](calculate_planned_progress_at_date.md) | Menghitung persentase progres rencana kumulatif (0.0 sampai 100.0) pada `target_date` berdasarkan distribusi bobot node workflow. |
| [calculate_progress_from_milestones](calculate_progress_from_milestones.md) | Cumulative weight up to ``target_step``. ``nodes``, when given, are the nodes of its workflow. |
| [get_milestone_for_progress](get_milestone_for_progress.md) | Mengembalikan `WorkflowNode` terjauh yang bobot kumulatifnya tidak melebihi nilai `progress_pct`. |
| [get_or_create_workflow_instance](get_or_create_workflow_instance.md) | Mengambil atau membuat `WorkflowInstance` untuk item biaya menggunakan `WorkflowTemplate` aktif yang sesuai. |
| [get_planned_dates](get_planned_dates.md) | Mengembalikan pasangan tanggal `(start, target)` dari item, proyek induknya, atau tanggal fallback bawaan. |
| [initialize_planned_milestone_dates](initialize_planned_milestone_dates.md) | Populates the planned_date column for all milestones related to this cost item's workflow using your existing cumulative weight distribution logic. |
| [planned_step_at](planned_step_at.md) | The last node whose weight-spread planned date is on or before ``target_date``. |
| [read_progress](read_progress.md) | ``{item.pk: (planned_step, planned_progress, actual_progress)}`` for many items. |
| [save](save.md) | Menghitung `planned` dan `actual`, mengisi klasifikasi bawaan, menginisialisasi tanggal milestone, serta mencatat perubahan `actual_step`. |
| [workflow_nodes](workflow_nodes.md) | Nodes of the active template this item follows, in sequence. |
