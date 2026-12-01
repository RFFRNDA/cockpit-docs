# MaterialClassRequirement

One class society a component must be certified by; any one of a component's rows suffices.

## Definition

- **Type:** Class
- **Namespace:** `scm.models`
- **Bases:** `models.Model`

```python
class MaterialClassRequirement
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [component](attributes/component.md) | Relasi ForeignKey ke `MaterialCatalog` yang mensyaratkan sertifikasi kelas. |
| [society](attributes/society.md) | Relasi ForeignKey ke `ClassSociety` yang disyaratkan bagi komponen. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |
