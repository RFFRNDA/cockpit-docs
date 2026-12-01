# pinishi.models

Definisi model data, pilihan enumerasi, dan konstanta pengadaan serta proyek untuk aplikasi Pinishi.

## Definition

- **Type:** Module
- **Module:** Pinishi
- **Namespace:** `pinishi.models`

## Classes

| Class | Description |
| :--- | :--- |
| [BatchOwner](classes/BatchOwner/index.md) | Divisi yang memegang sebuah batch material. |
| [BodComment](classes/BodComment/index.md) | A BoD comment on a request to the BoD. |
| [BodRequest](classes/BodRequest/index.md) | Model permintaan keputusan kepada BoD pada suatu proyek beserta status penyelesaiannya. |
| [BusinessProcess](classes/BusinessProcess/index.md) | Pilihan `TextChoices` yang mendefinisikan urutan tahapan proses pengadaan material. |
| [Currency](classes/Currency/index.md) | Pilihan `TextChoices` untuk kode mata uang yang digunakan pada data keuangan milestone dan cicilan pembayaran. |
| [FileNamesMixin](classes/FileNamesMixin/index.md) | Name and extension of an uploaded `file`, shared by the document models. |
| [HeldDiscussionChoice](classes/HeldDiscussionChoice/index.md) | One numbered project a held message's sender was offered: "2" picks position 2, "ya" the only one. |
| [HeldDiscussionMessage](classes/HeldDiscussionMessage/index.md) | A WhatsApp message the Diskusi Agent holds until its sender says which project it is for. |
| [HeldDocumentFiling](classes/HeldDocumentFiling/index.md) | The question a sender is answering about the files they sent to the Document Agent: where do these go. |
| [HeldProjectDocument](classes/HeldProjectDocument/index.md) | A file sent over WhatsApp that waits for its sender to say which project, material or issue it is for. |
| [LeadTimeUnit](classes/LeadTimeUnit/index.md) | Pilihan `TextChoices` untuk satuan waktu lead time pengadaan material. |
| [MaterialDocument](classes/MaterialDocument/index.md) | Dokumen pendukung yang menempel ke satu batch material. |
| [MilestoneCashIn](classes/MilestoneCashIn/index.md) | Cash-in plan and actual of one milestone, typed in on the Milestones tab. |
| [MilestoneProcess](classes/MilestoneProcess/index.md) | One step of a milestone's own process, shown in the Milestones tab. |
| [MilestoneProcessItem](classes/MilestoneProcessItem/index.md) | A line under a process: a detail (an attached PO, a document) or an approval step to tick off. |
| [MoM](classes/MoM/index.md) | Model catatan rapat (`Minutes of Meeting`) yang terhubung ke proyek. |
| [MoMAgenda](classes/MoMAgenda/index.md) | Model butir agenda tindak lanjut dalam sebuah `MoM` dengan format 5W+2H. |
| [Obstacle](classes/Obstacle/index.md) | Model kendala atau isu proyek yang dapat tertaut ke batch material dan mendukung alur komentar tim maupun BoD. |
| [ObstacleComment](classes/ObstacleComment/index.md) | A comment on an issue, from the team or from the BoD. |
| [ObstacleDocument](classes/ObstacleDocument/index.md) | Supporting document for one issue: a vendor letter, a damage photo, minutes. |
| [ObstacleSeen](classes/ObstacleSeen/index.md) | When a user last opened a project's Obstacles tab, per user and project. |
| [PaymentInstallment](classes/PaymentInstallment/index.md) | One payment made toward a payment term (DP 20%, LC 80%, ...). |
| [PaymentInstrument](classes/PaymentInstrument/index.md) | Cara membayar. |
| [PaymentTerm](classes/PaymentTerm/index.md) | Satu potong dari instrumen pembayaran sebuah aktivitas. |
| [Pic](classes/Pic/index.md) | A named party that can own an issue and is neither an account nor a `BatchOwner` team. |
| [ProcurementOrigin](classes/ProcurementOrigin/index.md) | Asal pengadaan sebuah batch material: dalam negeri atau diimpor. |
| [Project](classes/Project/index.md) | Model proyek pembangunan atau pekerjaan kapal pada modul Pinishi. |
| [ProjectAiReport](classes/ProjectAiReport/index.md) | Subclasses ai_core.AiReportBase directly (brand new table, no migration risk) -- same pattern as marketing.ProjectAiReport. |
| [ProjectDiscussionAttachment](classes/ProjectDiscussionAttachment/index.md) | A file in a discussion message: a picture, document, video or voice note. |
| [ProjectDiscussionMessage](classes/ProjectDiscussionMessage/index.md) | Pesan obrolan tim di kartu Diskusi tab Overview, satu utas per project. |
| [PurchasingActivity](classes/PurchasingActivity/index.md) | Model aktivitas per tahap pengadaan pada sebuah batch material `PurchasingPlan`. |
| [PurchasingActivityComment](classes/PurchasingActivityComment/index.md) | Model komentar pengguna pada sebuah langkah aktivitas pengadaan (`PurchasingActivity`). |
| [PurchasingPlan](classes/PurchasingPlan/index.md) | Model rencana pengadaan satu batch material dalam proyek beserta jadwal target, lead time, pemilik, dan pelacakan progres tahapnya. |
| [RelatedDocument](classes/RelatedDocument/index.md) | Model dokumen terkait proyek yang diunggah langsung ke proyek dan dipakai pada tab MoM. |
| [SCurveData](classes/SCurveData/index.md) | One month of a project's planned S-curve. |
| [Shipment](classes/Shipment/index.md) | Satu pengiriman dari sebuah batch material. |
| [ShipType](classes/ShipType/index.md) | What a project builds, e.g. "Frigate" or "Floating Dock". |
| [TaskPhase](classes/TaskPhase/index.md) | Pilihan `TextChoices` untuk tujuh fase utama jadwal kerja proyek di Pinishi. |
| [TaskRegister](classes/TaskRegister/index.md) | Model baris daftar pekerjaan atau milestone pada jadwal proyek. |
| [UrgencyLevel](classes/UrgencyLevel/index.md) | How soon a batch's goods are needed, or its lead time must start; read by `PurchasingPlan.urgency_level`. |
| [Yard](classes/Yard/index.md) | A yard or site where a project's work happens; one project may use several. |

## Attributes

| Attribute | Description |
| :--- | :--- |
| [INSTRUMENT_STAGES](attributes/INSTRUMENT_STAGES.md) | Pemetaan instrumen pembayaran bank (LC dan SKBDN) ke pasangan tahap pembukaan dan tahap sudah terbukanya di `BusinessProcess`. |
| [LEAD_TIME_STAGES](attributes/LEAD_TIME_STAGES.md) | Tuple tahapan `BusinessProcess` yang dicakup oleh lead time, mulai dari `PRODUCTION` hingga `RECEIVING`. |
| [LEAD_TIME_UNIT_DAYS](attributes/LEAD_TIME_UNIT_DAYS.md) | Konversi satuan lead time (`LeadTimeUnit`) ke jumlah hari per satuan dengan 1 bulan dihitung 30 hari. |
| [PROCUREMENT_ORIGIN_STAGES](attributes/PROCUREMENT_ORIGIN_STAGES.md) | Pemetaan klasifikasi pengadaan (`LOCAL` dan `IMPORT`) ke urutan tahapan `BusinessProcess` yang berlaku pada masing-masing jalur. |
| [SHIPMENT_STAGES](attributes/SHIPMENT_STAGES.md) | Tuple tahapan `BusinessProcess` yang boleh dicatat per pengiriman (`Shipment`), mulai dari `SHIPMENT_ETD` hingga `RECEIVING`. |
| [SINGKATAN_TAHAP](attributes/SINGKATAN_TAHAP.md) | Pemetaan kode tahap `BusinessProcess` ke label singkat untuk tampilan tabel material di layar. |
| [STAGE_OWNER](attributes/STAGE_OWNER.md) | Pemetaan setiap tahap `BusinessProcess` ke divisi pemiliknya (`BatchOwner`) untuk rekap tanggungan tim. |
| [URGENCY_HIGH_DAYS](attributes/URGENCY_HIGH_DAYS.md) | Batas selisih hari (14 hari) sebelum tanggal pakai atau tenggat mulai agar sebuah batch ditandai tingkat urgensi Segera. |
| [URGENCY_MEDIUM_DAYS](attributes/URGENCY_MEDIUM_DAYS.md) | Batas selisih hari (30 hari) sebelum tanggal pakai atau tenggat mulai agar sebuah batch ditandai tingkat urgensi Dekat. |
