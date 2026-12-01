# Scheme

Cara imbal hasil sebuah campaign dihitung.

## Definition

- **Type:** Class
- **Namespace:** `shipfund.models`
- **Bases:** `models.Model`

```python
class Scheme
```

## Remarks

Basis multi-table; yang konkret turunannya, dan tiap turunan memuat persis
parameter yang dipakai rumusnya sendiri. Parameter itu sebelumnya kolom
tanpa syarat di `Campaign` -- ketiganya terisi di setiap campaign walau
hanya sebagian yang dipakai skema terpilihnya. Bentuk itu tidak punya tempat
untuk menuliskan rentang sah sebuah parameter, karena "nisbah itu 0 sampai
100" benar untuk skema yang memakainya dan tidak berarti apa-apa untuk yang
tidak; nisbah 150 karena itu bisa tersimpan tanpa satu pun keluhan.

Sesudah dipecah, kombinasi yang tidak punya arti -- rate tetap pada akad
bagi hasil -- tidak punya kolom untuk ditempati, bukan sekadar tertolak
validator.

Rumusnya sendiri tidak tinggal di sini melainkan di `calculations`, yang
tidak mengimpor Django sama sekali. Yang disediakan tiap turunan cuma`perhitungan`: kembarannya di sana, terisi angka miliknya.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [dibuat_pada](attributes/dibuat_pada.md) | Waktu pencatatan baris skema imbal hasil secara otomatis. |
| [HITUNG](attributes/HITUNG.md) | Atribut kelas yang menunjuk kelas perhitungan di modul calculations pada setiap turunan konkret Scheme. |
| [konkret](attributes/konkret.md) | Baris turunannya. Query pada `Scheme` mengembalikan baris basis, dan basis tidak tahu parameter apa pun -- semuanya tinggal di tabel anak. |
| [perhitungan](attributes/perhitungan.md) | Kembaran baris ini di `calculations`, terisi parameternya. |
| [tipe](attributes/tipe.md) | Kode tipe skema yang disetel otomatis dari HITUNG.TIPE saat penyimpanan dan bersifat tidak dapat disunting. |

## Methods

| Method | Description |
| :--- | :--- |
| [save](methods/save.md) | Mengisi kolom tipe dari HITUNG.TIPE apabila HITUNG terdefinisi sebelum menyimpan baris skema ke database. |
