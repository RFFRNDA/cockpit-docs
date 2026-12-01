# MoMAgenda

Model butir agenda tindak lanjut dalam sebuah `MoM` di Localization dengan format 5W+2H.

## Definition

- **Type:** Class
- **Namespace:** `localization.models`
- **Bases:** `models.Model`

```python
class MoMAgenda
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [how](attributes/how.md) | Uraian cara pelaksanaan atau tindak lanjut agenda (`How`). |
| [how_much](attributes/how_much.md) | Perkiraan biaya atau besaran sumber daya terkait agenda (`How much`). |
| [mom](attributes/mom.md) | FK ke `MoM` induk tempat agenda tercatat. |
| [what](attributes/what.md) | Pokok bahasan atau pekerjaan pada agenda (`What`). |
| [when](attributes/when.md) | Tanggal target pelaksanaan agenda secara opsional (`When`). |
| [who](attributes/who.md) | Penanggung jawab (PIC) butir agenda (`Who`). |
| [why](attributes/why.md) | Alasan atau latar belakang agenda (`Why`). |
