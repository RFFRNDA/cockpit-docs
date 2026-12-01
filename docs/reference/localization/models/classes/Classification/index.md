# Classification

A ship classification society, e.g. BKI or LR.

## Definition

- **Type:** Class
- **Namespace:** `localization.models`
- **Bases:** `models.Model`

```python
class Classification
```

## Remarks

The name is what the seeder and people look a society up by, and there is
no code beside it, so it is the identity: unique ignoring case.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [name](attributes/name.md) | Nama badan klasifikasi kapal. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi `Meta` dengan `UniqueConstraint` case-insensitive pada kolom `name`. |
