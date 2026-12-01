# Classes (pinishi.models)

| Class | Description |
| :--- | :--- |
| [BatchOwner](BatchOwner/index.md) | Divisi yang memegang sebuah batch material. |
| [BodComment](BodComment/index.md) | A BoD comment on a request to the BoD. |
| [BodRequest](BodRequest/index.md) | - |
| [BusinessProcess](BusinessProcess/index.md) | - |
| [Currency](Currency/index.md) | - |
| [FileNamesMixin](FileNamesMixin/index.md) | Name and extension of an uploaded `file`, shared by the document models. |
| [HeldDiscussionChoice](HeldDiscussionChoice/index.md) | One numbered project a held message's sender was offered: "2" picks position 2, "ya" the only one. |
| [HeldDiscussionMessage](HeldDiscussionMessage/index.md) | A WhatsApp message the Diskusi Agent holds until its sender says which project it is for. |
| [HeldDocumentFiling](HeldDocumentFiling/index.md) | The question a sender is answering about the files they sent to the Document Agent: where do these go. |
| [HeldProjectDocument](HeldProjectDocument/index.md) | A file sent over WhatsApp that waits for its sender to say which project, material or issue it is for. |
| [LeadTimeUnit](LeadTimeUnit/index.md) | - |
| [MaterialDocument](MaterialDocument/index.md) | Dokumen pendukung yang menempel ke satu batch material. |
| [MilestoneCashIn](MilestoneCashIn/index.md) | Cash-in plan and actual of one milestone, typed in on the Milestones tab. |
| [MilestoneProcess](MilestoneProcess/index.md) | One step of a milestone's own process, shown in the Milestones tab. |
| [MilestoneProcessItem](MilestoneProcessItem/index.md) | A line under a process: a detail (an attached PO, a document) or an approval step to tick off. |
| [MoM](MoM/index.md) | - |
| [MoMAgenda](MoMAgenda/index.md) | - |
| [Obstacle](Obstacle/index.md) | - |
| [ObstacleComment](ObstacleComment/index.md) | A comment on an issue, from the team or from the BoD. |
| [ObstacleDocument](ObstacleDocument/index.md) | Supporting document for one issue: a vendor letter, a damage photo, minutes. |
| [ObstacleSeen](ObstacleSeen/index.md) | When a user last opened a project's Obstacles tab, per user and project. |
| [PaymentInstallment](PaymentInstallment/index.md) | One payment made toward a payment term (DP 20%, LC 80%, ...). |
| [PaymentInstrument](PaymentInstrument/index.md) | Cara membayar. |
| [PaymentTerm](PaymentTerm/index.md) | Satu potong dari instrumen pembayaran sebuah aktivitas. |
| [Pic](Pic/index.md) | A named party that can own an issue and is neither an account nor a `BatchOwner` team. |
| [ProcurementOrigin](ProcurementOrigin/index.md) | Asal pengadaan sebuah batch material: dalam negeri atau diimpor. |
| [Project](Project/index.md) | - |
| [ProjectAiReport](ProjectAiReport/index.md) | Subclasses ai_core.AiReportBase directly (brand new table, no migration risk) -- same pattern as marketing.ProjectAiReport. |
| [ProjectDiscussionAttachment](ProjectDiscussionAttachment/index.md) | A file in a discussion message: a picture, document, video or voice note. |
| [ProjectDiscussionMessage](ProjectDiscussionMessage/index.md) | Pesan obrolan tim di kartu Diskusi tab Overview, satu utas per project. |
| [PurchasingActivity](PurchasingActivity/index.md) | - |
| [PurchasingActivityComment](PurchasingActivityComment/index.md) | - |
| [PurchasingPlan](PurchasingPlan/index.md) | - |
| [RelatedDocument](RelatedDocument/index.md) | - |
| [SCurveData](SCurveData/index.md) | One month of a project's planned S-curve. |
| [Shipment](Shipment/index.md) | Satu pengiriman dari sebuah batch material. |
| [ShipType](ShipType/index.md) | What a project builds, e.g. "Frigate" or "Floating Dock". |
| [TaskPhase](TaskPhase/index.md) | - |
| [TaskRegister](TaskRegister/index.md) | - |
| [UrgencyLevel](UrgencyLevel/index.md) | How soon a batch's goods are needed, or its lead time must start; read by `PurchasingPlan.urgency_level`. |
| [Yard](Yard/index.md) | A yard or site where a project's work happens; one project may use several. |
