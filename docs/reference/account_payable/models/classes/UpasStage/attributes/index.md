# Attributes (UpasStage)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [actual_cost](actual_cost.md) | - | Realisasi biaya UPAS tahap ini dari rekap bank, jika tersedia. |
| [age_days](age_days.md) | - | Days from the start to today. Counted when asked, never stored. |
| [days_left](days_left.md) | - | Days from today to the due day, negative once it has passed. Counted when asked, never stored. |
| [document](document.md) | - | Relasi foreign key ke `FacilityUsageDocument` induk dari tahap UPAS ini. |
| [document_status](document_status.md) | - | Relasi opsional ke `InstrumentStatus` yang mencatat Status Dokumen tahap ini. |
| [due_on](due_on.md) | - | Tanggal jatuh tempo pelunasan tahap UPAS oleh perusahaan ke bank. |
| [estimated_cost](estimated_cost.md) | - | Estimasi biaya UPAS tahap ini dari rekap bank, jika tersedia. |
| [length_days](length_days.md) | - | Days from the start to the due day. |
| [settled_on](settled_on.md) | - | Tanggal pelunasan tahap UPAS kepada bank, atau null selama masih berjalan. |
| [settlement_amount](settlement_amount.md) | - | Nominal pelunasan tahap UPAS dari rekap bank, jika tersedia. |
| [started_on](started_on.md) | - | Tanggal mulai tahap UPAS saat bank melakukan pembayaran kepada penjual. |
