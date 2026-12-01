# process_label

Nama langkah di layar, dengan instrumen menggantikan daftar di kurung.

## Definition

- **Type:** Attribute
- **Namespace:** `pinishi.models`
- **Class:** `PurchasingActivity`

## Remarks

Label stage pembayaran menyebut ketiga instrumen supaya artinya jelas
selama belum ada yang dipilih. Begitu dipilih, rinciannya (mis. "DP 15%
+ LC 85%", atau "LC 100%" untuk instrumen tunggal) yang menggantikan
daftarnya. Instrumen hanya disimpan di `payment_terms`.
