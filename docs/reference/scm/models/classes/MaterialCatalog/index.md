# MaterialCatalog

Master Engineering Registry for standard shipbuilding components. Maintained by the SCM app, referenced across all shipyard projects.

## Definition

- **Type:** Class
- **Namespace:** `scm.models`
- **Bases:** `models.Model`

```python
class MaterialCatalog
```

## Remarks

``specification`` is free text for people to read. The class societies a
component requires are rows of ``MaterialClassRequirement``: matching the
society codes inside the text read "COLREGs" as a Lloyd's Register rule.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [category](attributes/category.md) | - |
| [CATEGORY_CHOICES](attributes/CATEGORY_CHOICES.md) | - |
| [name](attributes/name.md) | - |
| [part_no](attributes/part_no.md) | - |
| [required_societies](attributes/required_societies.md) | - |
| [specification](attributes/specification.md) | - |
| [unit_of_measure](attributes/unit_of_measure.md) | - |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |
