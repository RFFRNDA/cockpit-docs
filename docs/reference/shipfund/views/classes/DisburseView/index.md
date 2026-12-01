# DisburseView

Meminta kustodian mencairkan dana atas satu milestone yang lolos surveyor.

## Definition

- **Type:** Class
- **Namespace:** `shipfund.views`
- **Bases:** `ButuhIzin`, `View`

```python
class DisburseView
```

## Remarks

**Yang dikerjakan view ini mengirim instruksi, bukan memindahkan uang.**
Saldo escrow tidak berubah sedikit pun di sini; ia bergerak saat kustodian
mengabarkan instruksinya sudah dieksekusi, dan yang mengerjakannya`escrow.catat_eksekusi`. Sebelum pemisahan ini ada, satu klik di halaman
ini menandai `CAIR` sekaligus mengurangi saldo -- yang artinya penerbitnya
memindahkan uang investor atas keputusannya sendiri.
`AppAccessMiddleware` does not guard this route on its own, and the reason
is written down so the guard is not dropped again: the middleware answers
"may this person open the shipfund module?", and for the `investor` role
the answer is yes, with write access, because it holds `shipfund` at`delete`, not `view`. Without the `izin` line below, one POST from any
investor account is enough to disburse money; hiding the button in the
template stops nothing.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [izin](attributes/izin.md) | Tuple scope izin kemampuan.ISSUER yang membatasi pengiriman instruksi pencairan ke kustodian. |

## Methods

| Method | Description |
| :--- | :--- |
| [post](methods/post.md) | Memvalidasi verifikasi milestone, persetujuan admin, keaktifan campaign, dan kecukupan dana_tersedia escrow sebelum mengirim instruksi PENCAIRAN ke kustodian dan menandai DIINSTRUKSIKAN. |
