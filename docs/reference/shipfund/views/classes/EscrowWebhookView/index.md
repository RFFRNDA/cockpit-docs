# EscrowWebhookView

Kabar dari kustodian: setoran mendarat, instruksi dieksekusi, atau ditolak.

## Definition

- **Type:** Class
- **Namespace:** `shipfund.views`
- **Bases:** `View`

```python
class EscrowWebhookView
```

## Remarks

Satu-satunya pintu masuk yang boleh menggerakkan saldo escrow. Ia sengaja
tidak mengenal sesi login: yang memanggilnya mesin, bukan orang, dan yang
membuktikan identitasnya rahasia bersama di header -- bukan cookie.
`csrf_exempt` karena itu, dan bukan karena kemudahan. Yang menggantikan
perlindungan CSRF di sini `SHIPFUND_ESCROW_WEBHOOK_SECRET`, dan **rahasia
yang kosong menolak semua panggilan**: endpoint yang memindahkan uang tidak
boleh terbuka hanya karena setelannya belum diisi. Arah default yang
kebalikannya -- "belum dikonfigurasi berarti terima saja" -- adalah cara
paling mudah lingkungan staging jadi bisa mencairkan dana produksi.

## Methods

| Method | Description |
| :--- | :--- |
| [post](methods/post.md) | Memverifikasi header X-Escrow-Secret dengan perbandingan waktu konstan, mem-parsing payload JSON Webhook, dan menjalankan catat_setoran, catat_eksekusi, atau catat_penolakan dengan respons JSON. |
