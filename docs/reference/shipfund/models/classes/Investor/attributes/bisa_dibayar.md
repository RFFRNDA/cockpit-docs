# bisa_dibayar

Punya alamat pulang untuk imbal hasil dan pokoknya?

## Definition

- **Type:** Attribute
- **Namespace:** `shipfund.models`
- **Class:** `Investor`

## Remarks

Dipisah dari `boleh_menempatkan` karena keduanya menjaga arah yang
berbeda dan tidak selalu jatuh bersamaan: investor terverifikasi yang
belum mengisi rekening tetap boleh menempatkan dana, tapi instruksi
pembayaran untuknya tidak punya tujuan.
