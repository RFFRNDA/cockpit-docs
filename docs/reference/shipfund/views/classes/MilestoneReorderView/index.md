# MilestoneReorderView

Menukar sebuah tahap dengan tetangganya di daftar.

## Definition

- **Type:** Class
- **Namespace:** `shipfund.views`
- **Bases:** `ButuhIzin`, `View`

```python
class MilestoneReorderView
```

## Remarks

Bertukar tempat, bukan mengetik ulang nomornya. Nomor yang diketik tangan
hampir selalu nomor yang sudah dipakai tahap lain, dan yang dibutuhkan
orangnya toh cuma satu langkah naik atau turun.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [izin](attributes/izin.md) | Tuple scope izin kemampuan.CAMPAIGNS yang membatasi pengubahan urutan milestone. |

## Methods

| Method | Description |
| :--- | :--- |
| [post](methods/post.md) | Memeriksa hak perencana dan status rencana_boleh_diubah pada milestone serta tetangganya, lalu menukar nilai urutan keduanya secara atomik melalui nilai parkir sementara. |
