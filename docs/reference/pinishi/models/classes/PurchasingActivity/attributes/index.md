# Attributes (PurchasingActivity)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [description](description.md) | - | Keterangan atau catatan detail langkah pengadaan secara opsional. |
| [is_complete](is_complete.md) | - | Penanda boolean apakah aktivitas pada tahap ini sudah tuntas. |
| [leadtime](leadtime.md) | - | Teks keterangan durasi atau target waktu untuk langkah aktivitas ini. |
| [obstacle](obstacle.md) | - | Catatan kendala pada tahap pengadaan ini secara opsional. |
| [payment_instrument](payment_instrument.md) | - | The instrument when the payment is not split, else None (read by the feed and forms). |
| [pic](pic.md) | - | Penanggung jawab yang mengerjakan langkah aktivitas ini. |
| [process_label](process_label.md) | - | Nama langkah di layar, dengan instrumen menggantikan daftar di kurung. |
| [process_type](process_type.md) | - | Tahap proses pengadaan berdasarkan pilihan `BusinessProcess`. |
| [project_id](project_id.md) | - | Properti yang mengembalikan `project_id` melalui `purchasing_plan` induknya. |
| [purchasing_plan](purchasing_plan.md) | - | FK ke batch `PurchasingPlan` pemilik aktivitas ini. |
| [shipment](shipment.md) | - | FK opsional ke `Shipment` apabila aktivitas hanya berlaku untuk satu pengiriman tertentu pada tahap `SHIPMENT_STAGES`. |
| [status](status.md) | - | Catatan status progres aktivitas selama masih berjalan. |
| [status_label](status_label.md) | - | Properti yang mengembalikan 'Done' apabila `is_complete` bernilai benar, atau teks `status` jika belum. |
