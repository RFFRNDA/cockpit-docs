# PurchasingActivity

Model aktivitas per tahap pengadaan pada sebuah batch material `PurchasingPlan`.

## Definition

- **Type:** Class
- **Namespace:** `pinishi.models`
- **Bases:** `models.Model`

```python
class PurchasingActivity
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [description](attributes/description.md) | Keterangan atau catatan detail langkah pengadaan secara opsional. |
| [is_complete](attributes/is_complete.md) | Penanda boolean apakah aktivitas pada tahap ini sudah tuntas. |
| [leadtime](attributes/leadtime.md) | Teks keterangan durasi atau target waktu untuk langkah aktivitas ini. |
| [obstacle](attributes/obstacle.md) | Catatan kendala pada tahap pengadaan ini secara opsional. |
| [payment_instrument](attributes/payment_instrument.md) | The instrument when the payment is not split, else None (read by the feed and forms). |
| [pic](attributes/pic.md) | Penanggung jawab yang mengerjakan langkah aktivitas ini. |
| [process_label](attributes/process_label.md) | Nama langkah di layar, dengan instrumen menggantikan daftar di kurung. |
| [process_type](attributes/process_type.md) | Tahap proses pengadaan berdasarkan pilihan `BusinessProcess`. |
| [project_id](attributes/project_id.md) | Properti yang mengembalikan `project_id` melalui `purchasing_plan` induknya. |
| [purchasing_plan](attributes/purchasing_plan.md) | FK ke batch `PurchasingPlan` pemilik aktivitas ini. |
| [shipment](attributes/shipment.md) | FK opsional ke `Shipment` apabila aktivitas hanya berlaku untuk satu pengiriman tertentu pada tahap `SHIPMENT_STAGES`. |
| [status](attributes/status.md) | Catatan status progres aktivitas selama masih berjalan. |
| [status_label](attributes/status_label.md) | Properti yang mengembalikan 'Done' apabila `is_complete` bernilai benar, atau teks `status` jika belum. |

## Methods

| Method | Description |
| :--- | :--- |
| [clean](methods/clean.md) | Memvalidasi keterkaitan `shipment` serta menolak kata selesai pada `status` bila `is_complete` belum dicentang. |
| [save](methods/save.md) | Memeriksa validitas `shipment` lewat `_check_shipment()` sebelum menyimpan baris. |
