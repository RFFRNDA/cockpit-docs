# Label

Model label bersama lintas papan Kanban untuk menandai card dengan nama unik tanpa membedakan huruf besar-kecil dan kode warna.

## Definition

- **Type:** Class
- **Namespace:** `agile.kanban.models`
- **Bases:** `models.Model`

```python
class Label
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [color](attributes/color.md) | Kode warna hex label dengan bawaan #64748B. |
| [name](attributes/name.md) | Nama label dengan panjang maksimal 50 karakter. |

## Methods

| Method | Description |
| :--- | :--- |
| [named](methods/named.md) | The label called `name` in any letter case, made when there is none. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi metadata model untuk pengurutan nama serta unique constraint nama case-insensitive. |
