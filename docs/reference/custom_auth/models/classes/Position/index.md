# Position

A post in the company's structure, as its holder is addressed by it: "CEO", "Head of Treasury".

## Definition

- **Type:** Class
- **Namespace:** `custom_auth.models`
- **Bases:** `models.Model`

```python
class Position
```

## Remarks

Not a role: a role is a package of module rights, and only some roles are posts (a Developer or a Superadmin
is none). A role points to the post it gives; several roles may give the same one.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [name](attributes/name.md) | Nama jabatan dalam struktur organisasi berbahasa Inggris yang ditampilkan sebelum nama pengguna. |
| [rank](attributes/rank.md) | Angka peringkat senioritas jabatan dengan nilai lebih kecil menandakan jabatan yang lebih tinggi. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi metadata model Position untuk mengurutkan baris berdasarkan (rank, name). |
