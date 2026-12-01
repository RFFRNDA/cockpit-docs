# Classes (pinishi.views)

| Class | Description |
| :--- | :--- |
| [AuthorOrModerator](AuthorOrModerator/index.md) | A comment's author edits and deletes it; so does whoever may delete on this tab. |
| [BodCommentDeleteView](BodCommentDeleteView/index.md) | Hapus komentar, pulang ke project tempat komentarnya tampil. |
| [BodCommentUpdateView](BodCommentUpdateView/index.md) | View berbasis kelas untuk mengubah `BodComment` dengan pembatasan akses `AuthorOrModerator`. |
| [BodRequestCreateView](BodRequestCreateView/index.md) | View berbasis kelas untuk membuat permintaan BoD baru (`BodRequest`). |
| [BodRequestDeleteView](BodRequestDeleteView/index.md) | View berbasis kelas untuk menghapus `BodRequest` dan kembali ke tab approvals proyek terkait. |
| [BodRequestUpdateView](BodRequestUpdateView/index.md) | View berbasis kelas untuk memperbarui data `BodRequest`. |
| [FormIsuTersempit](FormIsuTersempit/index.md) | Menyiapkan form isu dari layar tempat tombolnya ditekan. |
| [MilestoneCashInView](MilestoneCashInView/index.md) | Cash-in plan and actual of one milestone; the first save creates its row. |
| [MilestoneProcessCreateView](MilestoneProcessCreateView/index.md) | View berbasis kelas untuk menambahkan langkah `MilestoneProcess` baru pada suatu milestone. |
| [MilestoneProcessDeleteView](MilestoneProcessDeleteView/index.md) | View berbasis kelas untuk menghapus satu langkah `MilestoneProcess`. |
| [MilestoneProcessUpdateView](MilestoneProcessUpdateView/index.md) | View berbasis kelas untuk mengubah langkah `MilestoneProcess`. |
| [MilestoneProcessViewMixin](MilestoneProcessViewMixin/index.md) | A process reaches its project through its milestone, and lands back with that milestone open. |
| [ObstacleCommentDeleteView](ObstacleCommentDeleteView/index.md) | View berbasis kelas untuk menghapus `ObstacleComment` dengan pembatasan akses `AuthorOrModerator`. |
| [ObstacleCommentUpdateView](ObstacleCommentUpdateView/index.md) | View berbasis kelas untuk mengubah `ObstacleComment` dengan pembatasan akses `AuthorOrModerator`. |
| [ObstacleCreateView](ObstacleCreateView/index.md) | View berbasis kelas untuk mencatat kendala (`Obstacle`) baru dengan opsi proyek, batch, dan tahap yang dipersempit. |
| [ObstacleDeleteView](ObstacleDeleteView/index.md) | View berbasis kelas untuk menghapus data `Obstacle`. |
| [ObstacleUpdateView](ObstacleUpdateView/index.md) | View berbasis kelas untuk mengubah data `Obstacle`. |
| [PaymentInstallmentCreateView](PaymentInstallmentCreateView/index.md) | View berbasis kelas untuk mencatat cicilan pembayaran baru (`PaymentInstallment`) pada suatu `PaymentTerm`. |
| [PaymentInstallmentDeleteView](PaymentInstallmentDeleteView/index.md) | View berbasis kelas untuk menghapus baris `PaymentInstallment`. |
| [PaymentInstallmentUpdateView](PaymentInstallmentUpdateView/index.md) | View berbasis kelas untuk mengubah data `PaymentInstallment`. |
| [PaymentInstallmentViewMixin](PaymentInstallmentViewMixin/index.md) | Mixin dasar untuk form tambah dan ubah `PaymentInstallment` beserta script input nominal. |
| [PaymentTermCreateView](PaymentTermCreateView/index.md) | View berbasis kelas untuk menambahkan instrumen pembayaran (`PaymentTerm`) ke suatu `PurchasingActivity`. |
| [PaymentTermDeleteView](PaymentTermDeleteView/index.md) | View berbasis kelas untuk menghapus `PaymentTerm`. |
| [PaymentTermUpdateView](PaymentTermUpdateView/index.md) | View berbasis kelas untuk mengubah data `PaymentTerm`. |
| [ProjectCreateView](ProjectCreateView/index.md) | View berbasis kelas untuk membuat data `Project` baru di Pinishi. |
| [ProjectDeleteView](ProjectDeleteView/index.md) | View berbasis kelas untuk menghapus `Project` dengan perlindungan relasi terproteksi (`RefuseProtectedDeleteMixin`). |
| [ProjectUpdateView](ProjectUpdateView/index.md) | View berbasis kelas untuk mengubah data `Project` di Pinishi. |
| [PulangKeProjectIni](PulangKeProjectIni/index.md) | Untuk CRUD `Project` sendiri: objeknya itu project tujuannya. |
| [PulangKeProjectTerkait](PulangKeProjectTerkait/index.md) | `success_url` yang menyebut project dari objek yang barusan disimpan. |
| [PurchasingActivityCommentDeleteView](PurchasingActivityCommentDeleteView/index.md) | View berbasis kelas untuk menghapus `PurchasingActivityComment` dengan pembatasan akses `AuthorOrModerator`. |
| [PurchasingActivityCommentUpdateView](PurchasingActivityCommentUpdateView/index.md) | View berbasis kelas untuk mengubah `PurchasingActivityComment` dengan pembatasan akses `AuthorOrModerator`. |
| [PurchasingActivityCreateView](PurchasingActivityCreateView/index.md) | View berbasis kelas untuk membuat langkah aktivitas pengadaan (`PurchasingActivity`) baru. |
| [PurchasingActivityDeleteView](PurchasingActivityDeleteView/index.md) | View berbasis kelas untuk menghapus data `PurchasingActivity`. |
| [PurchasingActivityUpdateView](PurchasingActivityUpdateView/index.md) | View berbasis kelas untuk mengubah data `PurchasingActivity`. |
| [PurchasingPlanCreateView](PurchasingPlanCreateView/index.md) | View berbasis kelas untuk menambahkan batch rencana pengadaan material (`PurchasingPlan`) baru. |
| [PurchasingPlanDeleteView](PurchasingPlanDeleteView/index.md) | View berbasis kelas untuk menghapus batch rencana pengadaan (`PurchasingPlan`). |
| [PurchasingPlanUpdateView](PurchasingPlanUpdateView/index.md) | View berbasis kelas untuk mengubah data batch `PurchasingPlan`. |
| [ShipmentCreateView](ShipmentCreateView/index.md) | View berbasis kelas untuk menambahkan pengiriman baru (`Shipment`) pada suatu batch material. |
| [ShipmentDeleteView](ShipmentDeleteView/index.md) | View berbasis kelas untuk menghapus data pengiriman (`Shipment`). |
| [ShipmentUpdateView](ShipmentUpdateView/index.md) | View berbasis kelas untuk mengubah data pengiriman (`Shipment`). |
| [TaskRegisterCreateView](TaskRegisterCreateView/index.md) | View berbasis kelas untuk menambahkan baris pekerjaan atau milestone (`TaskRegister`) baru. |
| [TaskRegisterDeleteView](TaskRegisterDeleteView/index.md) | View berbasis kelas untuk menghapus baris `TaskRegister`. |
| [TaskRegisterUpdateView](TaskRegisterUpdateView/index.md) | View berbasis kelas untuk mengubah baris `TaskRegister`. |
