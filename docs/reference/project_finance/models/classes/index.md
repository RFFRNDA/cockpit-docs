# Classes (project_finance.models)

| Class | Description |
| :--- | :--- |
| [BODNote](BODNote/index.md) | Model catatan BOD (legacy) yang tertaut pada satu baris `CostItem`. |
| [CostItem](CostItem/index.md) | One budget line of a project, tracked through the nodes of its workflow template. |
| [EVMSnapshot](EVMSnapshot/index.md) | Cumulative planned value, earned value and cost of one cost item up to a date. |
| [MilestoneComparison](MilestoneComparison/index.md) | Dataclass hasil perbandingan progres rencana dan aktual satu `CostItem` pada tanggal acuan beserta statusnya. |
| [PillarType](PillarType/index.md) | Kelas `TextChoices` lima pilar biaya proyek (`MAN`, `MACHINE`, `MATERIAL`, `METHOD`, `MONEY`). |
| [StageType](StageType/index.md) | Kelas `TextChoices` lima tahapan pengadaan pada dashboard proyek (`SPEC_LOCK`, `PO_ISSUED`, `IN_PRODUCTION`, `LOGISTICS`, `ON_SITE`). |
| [WorkflowCondition](WorkflowCondition/index.md) | Model ekspresi kondisi validasi dan pesan kesalahan yang melekat pada suatu `WorkflowTransition`. |
| [WorkflowHistory](WorkflowHistory/index.md) | Model log riwayat perpindahan node workflow yang terjadi pada satu `WorkflowInstance`. |
| [WorkflowInstance](WorkflowInstance/index.md) | The workflow one cost item follows. Where it stands is ``cost_item.actual_step``. |
| [WorkflowNode](WorkflowNode/index.md) | Model satu node tahapan pada `WorkflowTemplate` beserta urutan, bobot progres, ikon, warna, dan pemetaan stage. |
| [WorkflowRole](WorkflowRole/index.md) | Model peran yang terkait dan bersifat wajib pada satu `WorkflowNode`. |
| [WorkflowTask](WorkflowTask/index.md) | One node of one item's workflow. It is done when ``actual_finish`` is set. |
| [WorkflowTemplate](WorkflowTemplate/index.md) | Model definisi template alur kerja per kombinasi `pillar` dan `pillar_class`. |
| [WorkflowTransition](WorkflowTransition/index.md) | Model aturan transisi berarah dari satu `WorkflowNode` ke node tujuan dalam satu template workflow. |
