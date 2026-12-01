# MarkPaidView

Meminta kustodian membayarkan satu kewajiban ke investor.

## Definition

- **Type:** Class
- **Namespace:** `shipfund.views`
- **Bases:** `ButuhIzin`, `View`

```python
class MarkPaidView
```

## Remarks

Peran yang sama dengan `DisburseView`, dan bentuknya sama pula: yang
dikirim instruksi, dan barisnya baru berstatus `DIBAYAR` saat kustodian
mengabarkan uangnya sudah pindah. Nama view-nya dipertahankan karena
rutenya sudah dipakai, tapi yang dikerjakannya bukan lagi menandai.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [izin](attributes/izin.md) | Tuple scope izin kemampuan.ISSUER yang membatasi pengiriman instruksi pembayaran kewajiban ke kustodian. |

## Methods

| Method | Description |
| :--- | :--- |
| [post](methods/post.md) | Memvalidasi status jadwal dan order, memastikan rekening tujuan investor terisi, memeriksa kecukupan dana tersedia escrow, lalu mengirim instruksi PEMBAYARAN ke kustodian dan menandai DIINSTRUKSIKAN. |
