# MinimumReturnScheme

Bagi hasil yang imbal hasilnya tidak turun di bawah satu lantai.

## Definition

- **Type:** Class
- **Namespace:** `shipfund.models`
- **Bases:** `Scheme`

```python
class MinimumReturnScheme
```

## Remarks

Turunan `Scheme` langsung, bukan turunan `ProfitSharingScheme`, walau
keduanya sama-sama memakai nisbah. Multi-table inheritance menyimpan tiap
lapis di tabelnya sendiri, jadi mewarisinya berarti tiap baris skema ini
duduk di tiga tabel dan tiap pembacaannya dua join -- ongkos yang dibayar
terus-menerus demi satu kolom yang tidak sampai sepuluh karakter. Di sisi
rumusnya pewarisan itu tetap ada dan memang berguna: `hitung.BagiHasilBerlantai`
turunan `hitung.BagiHasil`, dan di sana tidak ada tabel yang ikut.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [HITUNG](attributes/HITUNG.md) | Kelas perhitungan calculations.BagiHasilBerlantai yang dipakai oleh skema bagi hasil dengan imbal minimum. |
| [imbal_minimum](attributes/imbal_minimum.md) | Persentase imbal hasil minimum per tahun yang dijamin kepada investor. |
| [nisbah_investor](attributes/nisbah_investor.md) | Persentase porsi bagi hasil investor atas laba proyek pada skema bagi hasil berlantai. |
| [perhitungan](attributes/perhitungan.md) | Properti yang mengembalikan instance calculations.BagiHasilBerlantai terisi nisbah_investor dan imbal_minimum milik baris ini. |
