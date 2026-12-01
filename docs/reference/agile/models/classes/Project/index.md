# Project

Model proyek Scrum yang menyimpan kode unik, deskripsi, Product Owner, Scrum Master, dan daftar anggota tim.

## Definition

- **Type:** Class
- **Namespace:** `agile.models`
- **Bases:** `TimeStampedModel`

```python
class Project
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [description](attributes/description.md) | Deskripsi opsional mengenai proyek. |
| [key](attributes/key.md) | Kode kunci unik proyek dengan maksimal 10 karakter. |
| [members](attributes/members.md) | Relasi many-to-many ke pengguna yang menjadi anggota proyek. |
| [name](attributes/name.md) | Nama proyek Agile. |
| [product_owner](attributes/product_owner.md) | Relasi opsional ke pengguna yang berperan sebagai Product Owner proyek. |
| [scrum_master](attributes/scrum_master.md) | Relasi opsional ke pengguna yang berperan sebagai Scrum Master proyek. |
