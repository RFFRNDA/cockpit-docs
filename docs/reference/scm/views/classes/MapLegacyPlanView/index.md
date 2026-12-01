# MapLegacyPlanView

View endpoint untuk memetakan baris `PurchasingPlan` lama menjadi `SCMProjectRequirement`.

## Definition

- **Type:** Class
- **Namespace:** `scm.views`
- **Bases:** `View`

```python
class MapLegacyPlanView
```

## Methods

| Method | Description |
| :--- | :--- |
| [post](methods/post.md) | Menautkan `PurchasingPlan` ke `MaterialCatalog` serta `TaskRegister` yang sesuai dan membuat `SCMProjectRequirement` baru. |
