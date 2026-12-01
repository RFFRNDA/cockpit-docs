# Attributes (SupplierProgress)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [confirmation](confirmation.md) | - | Status konfirmasi milestone fabrikasi dari supplier. |
| [created_at](created_at.md) | - | Timestamp waktu dibuatnya catatan progres supplier. |
| [delay_reason](delay_reason.md) | - | Alasan keterlambatan progres fabrikasi apabila terjadi delay. |
| [factory_visit](factory_visit.md) | - | Detail lokasi dan catatan kunjungan pabrik. |
| [inspection_result](inspection_result.md) | - | Hasil evaluasi inspeksi kualitas pada progres terkait. |
| [inspection_schedule](inspection_schedule.md) | - | Tanggal jadwal pelaksanaan inspeksi pabrik. |
| [material_status](material_status.md) | - | Status ketersediaan bahan baku di pihak supplier. |
| [media_file](media_file.md) | - | Berkas media bukti progres fabrikasi yang divalidasi dengan `validate_media`. |
| [milestone](milestone.md) | - | Nama milestone fabrikasi dengan bawaan `'Confirmation'`. |
| [notes](notes.md) | - | Catatan hasil kunjungan pabrik atau keterangan progres fabrikasi. |
| [po](po.md) | - | Relasi ForeignKey ke `PurchaseOrder` yang dilaporkan progresnya. |
| [progress_percent](progress_percent.md) | - | Persentase capaian progres fabrikasi dalam bilangan bulat. |
| [remark](remark.md) | - | Catatan umum dari expeditor untuk progres supplier. |
