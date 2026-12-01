# Methods (PurchasingPlan)

| Method | Description |
| :--- | :--- |
| [clean](clean.md) | Memvalidasi bahwa `milestone` yang ditautkan berasal dari `project` yang sama dengan batch material ini. |
| [days_late](days_late.md) | The most a shipment not yet arrived is late by (`Shipment.days_late`), or the batch's own date while it has no shipment. Every reader of "late" goes through here, so the batch's late mark and the shipment card's "lewat tenggat" read one rule. |
| [projected_arrival](projected_arrival.md) | Tanggal paling cepat barangnya bisa tiba selama lead time-nya belum berjalan, atau None. |
| [save](save.md) | Menyimpan rencana pengadaan lalu menyelaraskan `project` pada seluruh isu tertaut yang proyeknya berbeda. |
| [shipment_path](shipment_path.md) | Rantai tahap satu pengiriman batch ini. |
| [urgency_level](urgency_level.md) | `UrgencyLevel` from how near `next_used_date` and `start_by` are, or None when neither is near. |
