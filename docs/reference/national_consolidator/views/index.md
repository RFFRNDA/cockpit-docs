# national_consolidator.views

View dashboard konsolidasi nasional, Gantt chart, pembaruan wilayah proyek, serta CRUD task terpadu.

## Definition

- **Type:** Module
- **Module:** National Consolidator
- **Namespace:** `national_consolidator.views`

## Classes

| Class | Description |
| :--- | :--- |
| [NationalDashboardView](classes/NationalDashboardView/index.md) | TemplateView dashboard konsolidasi nasional yang menampilkan KPI proyek, kurva S rata-rata, kendala, permintaan BoD, dan milestone pembelian. |
| [NationalGanttChartView](classes/NationalGanttChartView/index.md) | TemplateView yang menampilkan jadwal task seluruh proyek terkonsolidasi berdasarkan filter yang dipilih. |
| [ProjectRegionUpdateView](classes/ProjectRegionUpdateView/index.md) | UpdateView untuk memperbarui wilayah, tingkat prioritas, dan catatan pada satu NationalConsolidatedProject. |

## Functions

| Function | Description |
| :--- | :--- |
| [task_delete](functions/task_delete.md) | FBV to handle deleting a task. |
| [task_edit](functions/task_edit.md) | FBV to handle editing a task. |
| [task_list](functions/task_list.md) | Function‑based view to display all tasks and handle adding a new task. Includes filtering by search query (q), project, and phase. |
