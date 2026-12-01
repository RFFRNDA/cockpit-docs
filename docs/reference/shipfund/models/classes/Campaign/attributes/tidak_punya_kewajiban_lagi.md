# tidak_punya_kewajiban_lagi

Tiap penempatan yang pernah jadi uang sudah lunas?

## Definition

- **Type:** Attribute
- **Namespace:** `shipfund.models`
- **Class:** `Campaign`

## Remarks

Order yang masih `MENUNGGU_DANA` tidak menahan: uangnya tidak pernah
mendarat, jadi tidak ada kewajiban yang lahir darinya. Yang dikembalikan
juga tidak, dengan alasan yang sama dari arah sebaliknya -- uangnya
sudah pulang. Yang menahan cuma order `AKTIF`, dan setidaknya satu order
harus sudah lunas: campaign yang belum pernah menerima setoran apa pun
tidak selesai, ia cuma sepi.
