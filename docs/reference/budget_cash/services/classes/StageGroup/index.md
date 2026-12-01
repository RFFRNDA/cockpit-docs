# StageGroup

The materials not yet all received at one procurement step, as `(AccountRow, MaterialNeed)`.

## Definition

- **Type:** Class
- **Namespace:** `budget_cash.services`

```python
class StageGroup(stage: ProcurementStage, pairs: list)
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [late](attributes/late.md) | Past the PO deadline while short, or past the day of need once ordered in full (`MaterialNeed.overdue`). |
| [pairs](attributes/pairs.md) | Daftar pasangan `(AccountRow, MaterialNeed)` yang berada pada tahapan pengadaan ini. |
| [stage](attributes/stage.md) | Tahapan pengadaan (`ProcurementStage`) yang diwakili oleh grup ini. |
