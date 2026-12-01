# SCurveData

One month of a project's planned S-curve.

## Definition

- **Type:** Class
- **Namespace:** `pinishi.models`
- **Bases:** `models.Model`

```python
class SCurveData
```

## Remarks

The month is a date (the first of the month), not a label: labels held no
year, so a project crossing a year had two "Mei" rows and readers picked
whichever came last. Rows migration 0052 could not date (label unreadable,
or a project with no start date) keep `period` empty and are left out of
every reading.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [cost_progress](attributes/cost_progress.md) | - |
| [label](attributes/label.md) | - |
| [period](attributes/period.md) | - |
| [project](attributes/project.md) | - |
| [work_progress](attributes/work_progress.md) | - |

## Methods

| Method | Description |
| :--- | :--- |
| [save](methods/save.md) | - |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |
