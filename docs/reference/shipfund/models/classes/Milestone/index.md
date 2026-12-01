# Milestone

Satu tahap fisik pembangunan kapal.

## Definition

- **Type:** Class
- **Namespace:** `shipfund.models`
- **Bases:** `models.Model`

```python
class Milestone
```

## Remarks

Dipisah dari :class:`Disbursement`; sebelum ini keduanya satu tabel dan
halaman penerbit menyebut baris pencairan sebagai "milestone". Yang memaksa
pisah adalah masuknya surveyor sebagai pemakai: tahap fisik punya siklus
yang tidak dimiliki uang -- ia dilaporkan orang produksi, diperiksa
surveyor, bisa ditolak, lalu diajukan ulang. Pencairan cuma menunggu
tahapnya lolos. (An admin rejecting a disbursement judges the request for
money, its amount and date, not the work, and leaves the milestone alone.)

Selama keduanya satu baris, "dana sudah cair" dan "pekerjaannya sudah
diperiksa" tidak punya cara untuk berbeda, padahal justru selisih itu yang
ingin dilihat investor.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [aktual_mulai](attributes/aktual_mulai.md) | Tanggal aktual dimulainya pengerjaan fisik milestone. |
| [aktual_selesai](attributes/aktual_selesai.md) | Tanggal aktual selesainya pengerjaan fisik milestone. |
| [bobot_persen](attributes/bobot_persen.md) | Persentase bobot kontribusi milestone ini terhadap progres keseluruhan proyek. |
| [boleh_diajukan](attributes/boleh_diajukan.md) | Tahapnya boleh dikirim ke surveyor sekarang? |
| [boleh_dicairkan](attributes/boleh_dicairkan.md) | Pencairan dananya sah diajukan hanya setelah tahapnya lolos surveyor. |
| [boleh_diperiksa](attributes/boleh_diperiksa.md) | Surveyor boleh memutuskan tahap ini sekarang? |
| [bukti_masih_disusun](attributes/bukti_masih_disusun.md) | Bukti tahap ini masih berkas kerja produksi, belum bahan pemeriksaan? |
| [campaign](attributes/campaign.md) | Relasi ForeignKey ke Campaign pemilik milestone. |
| [can_request_disbursement](attributes/can_request_disbursement.md) | Its funds can be requested now: verified, no request yet, campaign not cancelled. |
| [catatan_surveyor](attributes/catatan_surveyor.md) | Catatan pemeriksaan dari surveyor yang disimpan saat verifikasi atau penolakan tahap. |
| [deskripsi](attributes/deskripsi.md) | Deskripsi pekerjaan fisik pada tahap milestone. |
| [dibuat_pada](attributes/dibuat_pada.md) | Waktu pembuatan catatan milestone secara otomatis. |
| [dipegang_produksi](attributes/dipegang_produksi.md) | Tahapnya sedang berada di tangan orang produksi? |
| [diubah_pada](attributes/diubah_pada.md) | Waktu pembaruan terakhir milestone secara otomatis. |
| [diverifikasi_oleh](attributes/diverifikasi_oleh.md) | Relasi ForeignKey opsional ke akun surveyor yang terakhir memverifikasi atau menolak milestone. |
| [diverifikasi_pada](attributes/diverifikasi_pada.md) | Waktu pencatatan keputusan verifikasi atau penolakan oleh surveyor. |
| [kekurangan_untuk_diajukan](attributes/kekurangan_untuk_diajukan.md) | Kalimat yang menyebut apa yang belum pantas dikirim ke surveyor. |
| [nama](attributes/nama.md) | Nama tahap fisik pembangunan kapal pada milestone. |
| [progres_boleh_diubah](attributes/progres_boleh_diubah.md) | Angka kemajuannya masih boleh disunting produksi? |
| [progres_persen](attributes/progres_persen.md) | Persentase kemajuan pengerjaan tahap milestone ini sendiri dalam rentang 0 hingga 100. |
| [rejection_note](attributes/rejection_note.md) | The surveyor's note while the stage sits rejected, '' otherwise. |
| [rencana_boleh_diubah](attributes/rencana_boleh_diubah.md) | Nama, bobot, dan tanggal rencananya masih boleh disunting? |
| [rencana_mulai](attributes/rencana_mulai.md) | Tanggal rencana dimulainya tahap milestone. |
| [rencana_selesai](attributes/rencana_selesai.md) | Tanggal rencana selesainya tahap milestone. |
| [SEBELUM_SURVEYOR](attributes/SEBELUM_SURVEYOR.md) | Tuple status milestone ('RENCANA', 'BERJALAN') yang menandakan tahap belum pernah diajukan ke surveyor. |
| [status](attributes/status.md) | Status pengerjaan dan verifikasi milestone sesuai pilihan pada STATUS_CHOICES. |
| [STATUS_CHOICES](attributes/STATUS_CHOICES.md) | Daftar pilihan status tahap fisik mulai dari RENCANA, BERJALAN, DIAJUKAN, TERVERIFIKASI, hingga DITOLAK. |
| [terlambat](attributes/terlambat.md) | Rencana selesainya sudah lewat tapi tahapnya belum diverifikasi. |
| [urutan](attributes/urutan.md) | Nomor urut tahap milestone yang bersifat unik dalam satu campaign. |

## Methods

| Method | Description |
| :--- | :--- |
| [clean](methods/clean.md) | Memvalidasi agar tanggal selesai rencana maupun aktual tidak mendahului tanggal mulainya masing-masing. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |
