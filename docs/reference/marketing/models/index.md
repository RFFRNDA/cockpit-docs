# marketing.models

Mendefinisikan model data modul Marketing yang mencakup proyek, jadwal tugas, rencana pengadaan, kendala, permintaan BoD, diskusi, dokumen, MoM, dan laporan AI proyek.

## Definition

- **Type:** Module
- **Module:** Marketing
- **Namespace:** `marketing.models`

## Classes

| Class | Description |
| :--- | :--- |
| [BodComment](classes/BodComment/index.md) | A BoD comment on a request to the BoD. |
| [BodRequest](classes/BodRequest/index.md) | Model permintaan persetujuan atau keputusan kepada Board of Directors (BoD) yang terkait dengan proyek Marketing. |
| [DocumentComment](classes/DocumentComment/index.md) | Model komentar pada dokumen terkait (RelatedDocument) proyek Marketing. |
| [MoM](classes/MoM/index.md) | Model Minutes of Meeting (MoM) yang mencatat judul, tanggal, lokasi, dan peserta rapat proyek Marketing. |
| [MoMAgenda](classes/MoMAgenda/index.md) | Model butir agenda 5W1H (what, why, who, when, how, how_much) di dalam satu MoM. |
| [Obstacle](classes/Obstacle/index.md) | Model kendala atau isu proyek Marketing beserta akar masalah, PIC, dampak, mitigasi, risiko biaya, dan status penyelesaiannya. |
| [ObstacleComment](classes/ObstacleComment/index.md) | A comment on an issue, from the team or from the BoD (`channel`), in the same shape as pinishi's. |
| [Pic](classes/Pic/index.md) | A team, division, or person without an account that can own an issue. |
| [Project](classes/Project/index.md) | Model data utama proyek Marketing beserta kode, pelanggan, jadwal, nilai kontrak, tipe kapal, yard, dan chat Telegram. |
| [ProjectAiReport](classes/ProjectAiReport/index.md) | First app to subclass ai_core.AiReportBase (abstract) directly -- unlike localization.ProjectAiReport, which was kept standalone to avoid touching an existing table (see AI_AGENT_TARGET_ARCHITECTURE.md §5a), this is a brand new table so there's no migration risk. `payload` from the abstract base is left unused here in favor of the explicit warnings_data/insights_data columns, to keep the same query/admin ergonomics as localization.ProjectAiReport (e.g. filtering/searching a real JSONField column by name rather than reaching into a generic blob). |
| [ProjectDiscussionMessage](classes/ProjectDiscussionMessage/index.md) | Obrolan tim satu project di kartu Diskusi dashboard. |
| [PurchasingPlan](classes/PurchasingPlan/index.md) | Model rencana pengadaan material proyek Marketing beserta urutan, tanggal mulai pengadaan, lead time, target, dan statusnya. |
| [RelatedDocument](classes/RelatedDocument/index.md) | A project document: an uploaded file, or a link when there is no file. |
| [ShipType](classes/ShipType/index.md) | What a project builds, e.g. "Floating Dock". |
| [TaskPhase](classes/TaskPhase/index.md) | Pilihan enum fase produksi warisan (PHASE1 hingga PHASE5) pada model TaskRegister. |
| [TaskRegister](classes/TaskRegister/index.md) | Model jadwal tugas dan milestone proyek Marketing beserta langkah flow pra-kontrak, PIC, tanggal rencana, dan tanggal aktual. |
| [Yard](classes/Yard/index.md) | A yard or site where a project's work happens; one project may use several. |
