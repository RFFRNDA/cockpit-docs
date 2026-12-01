# Package

A cost line of a campaign. Its status is read from the milestone payments linked to it.

## Definition

- **Type:** Class
- **Namespace:** `investment_marketplace.models`
- **Bases:** `models.Model`

```python
class Package
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [cost](attributes/cost.md) | - |
| [description](attributes/description.md) | - |
| [investment_project](attributes/investment_project.md) | - |
| [name](attributes/name.md) | - |
| [status](attributes/status.md) | DISBURSED once a linked milestone is paid out, ALLOCATED while one is approved. |
| [STATUS_LABELS](attributes/STATUS_LABELS.md) | - |

## Methods

| Method | Description |
| :--- | :--- |
| [get_status_display](methods/get_status_display.md) | - |
