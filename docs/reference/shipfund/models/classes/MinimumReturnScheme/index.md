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
| [HITUNG](attributes/HITUNG.md) | - |
| [imbal_minimum](attributes/imbal_minimum.md) | - |
| [nisbah_investor](attributes/nisbah_investor.md) | - |
| [perhitungan](attributes/perhitungan.md) | - |
