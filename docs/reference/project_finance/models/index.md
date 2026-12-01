# project_finance.models

Model pos anggaran proyek (`CostItem`), snapshot EVM, catatan BOD, serta template, node, transisi, dan tugas workflow.

## Definition

- **Type:** Module
- **Module:** Project Finance
- **Namespace:** `project_finance.models`

## Classes

| Class | Description |
| :--- | :--- |
| [BODNote](classes/BODNote/index.md) | Model catatan BOD (legacy) yang tertaut pada satu baris `CostItem`. |
| [CostItem](classes/CostItem/index.md) | One budget line of a project, tracked through the nodes of its workflow template. |
| [EVMSnapshot](classes/EVMSnapshot/index.md) | Cumulative planned value, earned value and cost of one cost item up to a date. |
| [MilestoneComparison](classes/MilestoneComparison/index.md) | Dataclass hasil perbandingan progres rencana dan aktual satu `CostItem` pada tanggal acuan beserta statusnya. |
| [PillarType](classes/PillarType/index.md) | Kelas `TextChoices` lima pilar biaya proyek (`MAN`, `MACHINE`, `MATERIAL`, `METHOD`, `MONEY`). |
| [StageType](classes/StageType/index.md) | Kelas `TextChoices` lima tahapan pengadaan pada dashboard proyek (`SPEC_LOCK`, `PO_ISSUED`, `IN_PRODUCTION`, `LOGISTICS`, `ON_SITE`). |
| [WorkflowCondition](classes/WorkflowCondition/index.md) | Model ekspresi kondisi validasi dan pesan kesalahan yang melekat pada suatu `WorkflowTransition`. |
| [WorkflowHistory](classes/WorkflowHistory/index.md) | Model log riwayat perpindahan node workflow yang terjadi pada satu `WorkflowInstance`. |
| [WorkflowInstance](classes/WorkflowInstance/index.md) | The workflow one cost item follows. Where it stands is ``cost_item.actual_step``. |
| [WorkflowNode](classes/WorkflowNode/index.md) | Model satu node tahapan pada `WorkflowTemplate` beserta urutan, bobot progres, ikon, warna, dan pemetaan stage. |
| [WorkflowRole](classes/WorkflowRole/index.md) | Model peran yang terkait dan bersifat wajib pada satu `WorkflowNode`. |
| [WorkflowTask](classes/WorkflowTask/index.md) | One node of one item's workflow. It is done when ``actual_finish`` is set. |
| [WorkflowTemplate](classes/WorkflowTemplate/index.md) | Model definisi template alur kerja per kombinasi `pillar` dan `pillar_class`. |
| [WorkflowTransition](classes/WorkflowTransition/index.md) | Model aturan transisi berarah dari satu `WorkflowNode` ke node tujuan dalam satu template workflow. |
