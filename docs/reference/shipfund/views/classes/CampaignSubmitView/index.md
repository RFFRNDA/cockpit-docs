# CampaignSubmitView

Project owner mengajukan campaign draft ke meja admin.

## Definition

- **Type:** Class
- **Namespace:** `shipfund.views`
- **Bases:** `ButuhIzin`, `View`

```python
class CampaignSubmitView
```

## Remarks

Gerbang ini yang menegakkan aturan-aturan yang baru punya arti kalau
seluruh daftar tahap dibaca sekaligus. Selama rencananya masih disusun,
daftar yang belum utuh adalah keadaan normal, jadi yang menahannya tombol
ini dan bukan form tiap tahap; alasan lengkapnya di`Campaign.rencana_belum_utuh`.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [izin](attributes/izin.md) | Tuple scope izin kemampuan.CAMPAIGNS yang membatasi pengajuan campaign kepada penyusun campaign. |

## Methods

| Method | Description |
| :--- | :--- |
| [post](methods/post.md) | Memeriksa kelayakan pengajuan campaign, hak perencana, dan kelengkapan rencana melalui rencana_belum_utuh sebelum mengubah status ke REVIEW dan mengirim notifikasi. |
