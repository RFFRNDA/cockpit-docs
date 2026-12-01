# Disbursement

Pencairan dana dari rekening escrow ke PT PAL, satu per milestone.

## Definition

- **Type:** Class
- **Namespace:** `shipfund.models`
- **Bases:** `models.Model`

```python
class Disbursement
```

## Remarks

Bertahap, bukan sekaligus: itu kendali pertama yang dipegang investor. Kalau
dana cair penuh di hari pertama, tidak ada apa pun yang tersisa untuk
dilaporkan ke investor selain janji.

Kendali keduanya di status di bawah. `DIINSTRUKSIKAN` bukan hiasan proses:
ia menandai bahwa PT PAL **meminta** dana cair, dan bahwa yang memutuskan
dana benar-benar berpindah adalah kustodian, bukan orang yang menekan
tombolnya. Sebelum status ini ada, `DisburseView` menandai `CAIR` sekaligus
mengurangi saldo dalam satu transaksi yang sama -- yang artinya penerbitnya
memindahkan uang investor atas keputusannya sendiri, dan rekeningnya bukan
escrow betulan.

Satu milestone satu pencairan, karena itu `OneToOneField`. Nama tahapnya
tidak disalin ke sini melainkan dibaca dari milestone-nya -- dua salinan
nama yang bisa berbeda adalah persis jenis duplikasi yang bikin laporan
tidak bisa dipercaya.

A request the admin rejects (`DITOLAK`) is not replaced by a new row: it
goes back to the owner, is corrected on the same row and resubmitted, the
same pattern as a campaign rejected at review and a milestone rejected by
the surveyor. That is why the `OneToOneField` still holds. The latest
rejection reason lives in `catatan_review`; older ones are not kept.
Rejection never touches the ledger: `Mutation` rows only appear after`DISETUJUI`.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [BELUM_DISETUJUI](attributes/BELUM_DISETUJUI.md) | - |
| [boleh_diinstruksikan](attributes/boleh_diinstruksikan.md) | Sudah boleh dikirim ke kustodian? |
| [boleh_diubah](attributes/boleh_diubah.md) | May the requester still edit the amount, date, and note? |
| [campaign](attributes/campaign.md) | Campaign tempat pencairan ini berada, lewat milestone-nya. |
| [catatan](attributes/catatan.md) | - |
| [catatan_review](attributes/catatan_review.md) | - |
| [menunggu_kustodian](attributes/menunggu_kustodian.md) | - |
| [milestone](attributes/milestone.md) | - |
| [nominal](attributes/nominal.md) | - |
| [status](attributes/status.md) | - |
| [STATUS_CHOICES](attributes/STATUS_CHOICES.md) | - |
| [tanggal](attributes/tanggal.md) | - |

## Methods

| Method | Description |
| :--- | :--- |
| [clean](methods/clean.md) | - |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |
