# Attributes (Milestone)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [aktual_mulai](aktual_mulai.md) | - | Tanggal aktual dimulainya pengerjaan fisik milestone. |
| [aktual_selesai](aktual_selesai.md) | - | Tanggal aktual selesainya pengerjaan fisik milestone. |
| [bobot_persen](bobot_persen.md) | - | Persentase bobot kontribusi milestone ini terhadap progres keseluruhan proyek. |
| [boleh_diajukan](boleh_diajukan.md) | - | Tahapnya boleh dikirim ke surveyor sekarang? |
| [boleh_dicairkan](boleh_dicairkan.md) | - | Pencairan dananya sah diajukan hanya setelah tahapnya lolos surveyor. |
| [boleh_diperiksa](boleh_diperiksa.md) | - | Surveyor boleh memutuskan tahap ini sekarang? |
| [bukti_masih_disusun](bukti_masih_disusun.md) | - | Bukti tahap ini masih berkas kerja produksi, belum bahan pemeriksaan? |
| [campaign](campaign.md) | - | Relasi ForeignKey ke Campaign pemilik milestone. |
| [can_request_disbursement](can_request_disbursement.md) | - | Its funds can be requested now: verified, no request yet, campaign not cancelled. |
| [catatan_surveyor](catatan_surveyor.md) | - | Catatan pemeriksaan dari surveyor yang disimpan saat verifikasi atau penolakan tahap. |
| [deskripsi](deskripsi.md) | - | Deskripsi pekerjaan fisik pada tahap milestone. |
| [dibuat_pada](dibuat_pada.md) | - | Waktu pembuatan catatan milestone secara otomatis. |
| [dipegang_produksi](dipegang_produksi.md) | - | Tahapnya sedang berada di tangan orang produksi? |
| [diubah_pada](diubah_pada.md) | - | Waktu pembaruan terakhir milestone secara otomatis. |
| [diverifikasi_oleh](diverifikasi_oleh.md) | - | Relasi ForeignKey opsional ke akun surveyor yang terakhir memverifikasi atau menolak milestone. |
| [diverifikasi_pada](diverifikasi_pada.md) | - | Waktu pencatatan keputusan verifikasi atau penolakan oleh surveyor. |
| [kekurangan_untuk_diajukan](kekurangan_untuk_diajukan.md) | - | Kalimat yang menyebut apa yang belum pantas dikirim ke surveyor. |
| [nama](nama.md) | - | Nama tahap fisik pembangunan kapal pada milestone. |
| [progres_boleh_diubah](progres_boleh_diubah.md) | - | Angka kemajuannya masih boleh disunting produksi? |
| [progres_persen](progres_persen.md) | - | Persentase kemajuan pengerjaan tahap milestone ini sendiri dalam rentang 0 hingga 100. |
| [rejection_note](rejection_note.md) | - | The surveyor's note while the stage sits rejected, '' otherwise. |
| [rencana_boleh_diubah](rencana_boleh_diubah.md) | - | Nama, bobot, dan tanggal rencananya masih boleh disunting? |
| [rencana_mulai](rencana_mulai.md) | - | Tanggal rencana dimulainya tahap milestone. |
| [rencana_selesai](rencana_selesai.md) | - | Tanggal rencana selesainya tahap milestone. |
| [SEBELUM_SURVEYOR](SEBELUM_SURVEYOR.md) | - | Tuple status milestone ('RENCANA', 'BERJALAN') yang menandakan tahap belum pernah diajukan ke surveyor. |
| [status](status.md) | - | Status pengerjaan dan verifikasi milestone sesuai pilihan pada STATUS_CHOICES. |
| [STATUS_CHOICES](STATUS_CHOICES.md) | - | Daftar pilihan status tahap fisik mulai dari RENCANA, BERJALAN, DIAJUKAN, TERVERIFIKASI, hingga DITOLAK. |
| [terlambat](terlambat.md) | - | Rencana selesainya sudah lewat tapi tahapnya belum diverifikasi. |
| [urutan](urutan.md) | - | Nomor urut tahap milestone yang bersifat unik dalam satu campaign. |
