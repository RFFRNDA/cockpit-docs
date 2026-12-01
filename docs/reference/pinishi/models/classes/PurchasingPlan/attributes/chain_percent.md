# chain_percent

Posisi batch ini di sepanjang rantai, dalam persen.

## Definition

- **Type:** Attribute
- **Namespace:** `pinishi.models`
- **Class:** `PurchasingPlan`

## Remarks

Yang diukur seberapa jauh ia menyusuri rantainya, bukan berapa
persen pekerjaannya rampung. Keduanya berbeda dan yang kedua tidak ada
datanya: tidak ada kolom yang menyimpan bobot tiap tahap, jadi menyebut
angka ini "progress pekerjaan" akan menjanjikan ketelitian yang tidak
dimilikinya.

Dihitung dari tahap tercatat terjauh, bukan dari jumlah tahap yang
terisi. Batch yang melompat dari PR langsung ke Production memang sudah
berada jauh, dan menghitung isian akan menyebutnya baru seperdelapan
jalan.
