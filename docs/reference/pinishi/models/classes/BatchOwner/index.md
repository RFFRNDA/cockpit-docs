# BatchOwner

Divisi yang memegang sebuah batch material.

## Definition

- **Type:** Class
- **Namespace:** `pinishi.models`
- **Bases:** `models.TextChoices`

```python
class BatchOwner
```

## Remarks

Diambil dari daftar material proyek berjalan, tempat tiap baris memang
menyebut salah satu dari ketiganya. Berpilihan supaya "Rantai pasok",
"rantai pasok", dan "R. Pasok" tidak jadi tiga pemilik berbeda yang tidak
bisa disaring.

Menambah divisi baru nanti cuma AlterField choices, no-op di Postgres.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [DESIGN](attributes/DESIGN.md) | - |
| [RANTAI_PASOK](attributes/RANTAI_PASOK.md) | - |
| [TREASURY](attributes/TREASURY.md) | - |
