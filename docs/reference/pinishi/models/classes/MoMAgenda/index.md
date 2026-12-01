# MoMAgenda

Model butir agenda tindak lanjut dalam sebuah `MoM` dengan format 5W+2H.

## Definition

- **Type:** Class
- **Namespace:** `pinishi.models`
- **Bases:** `models.Model`

```python
class MoMAgenda
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [how](attributes/how.md) | Uraian cara pelaksanaan atau langkah tindak lanjut agenda (`How`). |
| [how_much](attributes/how_much.md) | Perkiraan biaya, volume, atau besaran terkait agenda (`How much`). |
| [mom](attributes/mom.md) | FK ke `MoM` induk tempat agenda ini tercatat. |
| [what](attributes/what.md) | Topik atau pokok pekerjaan pada butir agenda (`What`). |
| [when](attributes/when.md) | Tanggal target atau waktu pelaksanaan agenda (`When`). |
| [who](attributes/who.md) | Penanggung jawab (PIC) butir agenda (`Who`). |
| [why](attributes/why.md) | Alasan atau latar belakang diperlukannya agenda (`Why`). |
