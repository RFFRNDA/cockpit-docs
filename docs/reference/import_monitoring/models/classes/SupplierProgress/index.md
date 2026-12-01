# SupplierProgress

Supplier Fabrication Progress (Module 3).

## Definition

- **Type:** Class
- **Namespace:** `import_monitoring.models`
- **Bases:** `models.Model`

```python
class SupplierProgress
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [confirmation](attributes/confirmation.md) | Status konfirmasi milestone fabrikasi dari supplier. |
| [created_at](attributes/created_at.md) | Timestamp waktu dibuatnya catatan progres supplier. |
| [delay_reason](attributes/delay_reason.md) | Alasan keterlambatan progres fabrikasi apabila terjadi delay. |
| [factory_visit](attributes/factory_visit.md) | Detail lokasi dan catatan kunjungan pabrik. |
| [inspection_result](attributes/inspection_result.md) | Hasil evaluasi inspeksi kualitas pada progres terkait. |
| [inspection_schedule](attributes/inspection_schedule.md) | Tanggal jadwal pelaksanaan inspeksi pabrik. |
| [material_status](attributes/material_status.md) | Status ketersediaan bahan baku di pihak supplier. |
| [media_file](attributes/media_file.md) | Berkas media bukti progres fabrikasi yang divalidasi dengan `validate_media`. |
| [milestone](attributes/milestone.md) | Nama milestone fabrikasi dengan bawaan `'Confirmation'`. |
| [notes](attributes/notes.md) | Catatan hasil kunjungan pabrik atau keterangan progres fabrikasi. |
| [po](attributes/po.md) | Relasi ForeignKey ke `PurchaseOrder` yang dilaporkan progresnya. |
| [progress_percent](attributes/progress_percent.md) | Persentase capaian progres fabrikasi dalam bilangan bulat. |
| [remark](attributes/remark.md) | Catatan umum dari expeditor untuk progres supplier. |
