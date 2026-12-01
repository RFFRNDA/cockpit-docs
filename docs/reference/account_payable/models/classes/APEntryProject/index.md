# APEntryProject

One project an AP is charged to.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.models`
- **Bases:** `models.Model`

```python
class APEntryProject
```

## Remarks

A through model of its own although it holds nothing else yet: a
per-project share of the amount is the plausible next need, and Django
cannot add `through=` to an M2M that already exists. Until then the share
is even and computed on read, never stored.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [entry](attributes/entry.md) | Relasi foreign key ke `APEntry` yang dibebankan ke proyek terkait. |
| [objects](attributes/objects.md) | Manager bawaan `APEntryProject` yang menggunakan `GuardedQuerySet`. |
| [project](attributes/project.md) | Relasi foreign key ke `Project` tujuan pembebanan `APEntry`. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi model `APEntryProject` yang menjamin keunikan pasangan `entry` dan `project`. |
