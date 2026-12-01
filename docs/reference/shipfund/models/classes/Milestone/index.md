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
| [aktual_mulai](attributes/aktual_mulai.md) | - |
| [aktual_selesai](attributes/aktual_selesai.md) | - |
| [bobot_persen](attributes/bobot_persen.md) | - |
| [boleh_diajukan](attributes/boleh_diajukan.md) | Tahapnya boleh dikirim ke surveyor sekarang? |
| [boleh_dicairkan](attributes/boleh_dicairkan.md) | Pencairan dananya sah diajukan hanya setelah tahapnya lolos surveyor. |
| [boleh_diperiksa](attributes/boleh_diperiksa.md) | Surveyor boleh memutuskan tahap ini sekarang? |
| [bukti_masih_disusun](attributes/bukti_masih_disusun.md) | Bukti tahap ini masih berkas kerja produksi, belum bahan pemeriksaan? |
| [campaign](attributes/campaign.md) | - |
| [can_request_disbursement](attributes/can_request_disbursement.md) | Its funds can be requested now: verified, no request yet, campaign not cancelled. |
| [catatan_surveyor](attributes/catatan_surveyor.md) | - |
| [deskripsi](attributes/deskripsi.md) | - |
| [dibuat_pada](attributes/dibuat_pada.md) | - |
| [dipegang_produksi](attributes/dipegang_produksi.md) | Tahapnya sedang berada di tangan orang produksi? |
| [diubah_pada](attributes/diubah_pada.md) | - |
| [diverifikasi_oleh](attributes/diverifikasi_oleh.md) | - |
| [diverifikasi_pada](attributes/diverifikasi_pada.md) | - |
| [kekurangan_untuk_diajukan](attributes/kekurangan_untuk_diajukan.md) | Kalimat yang menyebut apa yang belum pantas dikirim ke surveyor. |
| [nama](attributes/nama.md) | - |
| [progres_boleh_diubah](attributes/progres_boleh_diubah.md) | Angka kemajuannya masih boleh disunting produksi? |
| [progres_persen](attributes/progres_persen.md) | - |
| [rejection_note](attributes/rejection_note.md) | The surveyor's note while the stage sits rejected, '' otherwise. |
| [rencana_boleh_diubah](attributes/rencana_boleh_diubah.md) | Nama, bobot, dan tanggal rencananya masih boleh disunting? |
| [rencana_mulai](attributes/rencana_mulai.md) | - |
| [rencana_selesai](attributes/rencana_selesai.md) | - |
| [SEBELUM_SURVEYOR](attributes/SEBELUM_SURVEYOR.md) | - |
| [status](attributes/status.md) | - |
| [STATUS_CHOICES](attributes/STATUS_CHOICES.md) | - |
| [terlambat](attributes/terlambat.md) | Rencana selesainya sudah lewat tapi tahapnya belum diverifikasi. |
| [urutan](attributes/urutan.md) | - |

## Methods

| Method | Description |
| :--- | :--- |
| [clean](methods/clean.md) | - |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |
