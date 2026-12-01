# Attributes (Disbursement)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [BELUM_DISETUJUI](BELUM_DISETUJUI.md) | - | Tuple status pengajuan pencairan ('DIAJUKAN', 'DITOLAK') yang masih berada di tangan pengaju sebelum disetujui admin. |
| [boleh_diinstruksikan](boleh_diinstruksikan.md) | - | Sudah boleh dikirim ke kustodian? |
| [boleh_diubah](boleh_diubah.md) | - | May the requester still edit the amount, date, and note? |
| [campaign](campaign.md) | - | Campaign tempat pencairan ini berada, lewat milestone-nya. |
| [catatan](catatan.md) | - | Catatan tambahan yang disertakan pemohon saat mengajukan pencairan. |
| [catatan_review](catatan_review.md) | - | Alasan penolakan terbaru dari admin agar pengaju dapat memperbaiki dan mengajukan ulang permintaan pencairan. |
| [menunggu_kustodian](menunggu_kustodian.md) | - | Properti yang bernilai True apabila instruksi pencairan berstatus DIINSTRUKSIKAN dan menunggu eksekusi kustodian. |
| [milestone](milestone.md) | - | Relasi OneToOneField ke Milestone terverifikasi yang menjadi dasar pengajuan pencairan. |
| [nominal](nominal.md) | - | Jumlah dana dalam rupiah yang diajukan untuk dicairkan dari rekening escrow. |
| [status](status.md) | - | Status proses pengajuan dan eksekusi pencairan sesuai pilihan pada STATUS_CHOICES. |
| [STATUS_CHOICES](STATUS_CHOICES.md) | - | Daftar pilihan status pencairan mulai dari DIAJUKAN, DITOLAK, DISETUJUI, DIINSTRUKSIKAN, hingga CAIR. |
| [tanggal](tanggal.md) | - | Tanggal rencana pencairan dana yang diajukan. |
