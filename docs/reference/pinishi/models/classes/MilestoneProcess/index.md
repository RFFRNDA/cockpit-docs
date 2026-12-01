# MilestoneProcess

One step of a milestone's own process, shown in the Milestones tab.

## Definition

- **Type:** Class
- **Namespace:** `pinishi.models`
- **Bases:** `models.Model`

```python
class MilestoneProcess
```

## Remarks

Steps are data, not code: every milestone (a `TaskRegister` marked`is_milestone`) carries its own list, and two milestones need not share a
single step name or count. The columns follow the checkpoint sheets kept
per milestone (No, Dokumen, PIC, Proses Approval, Checklist, Keterangan).

Status is stored, not derived from dates: it is a checklist call made by a
person, and those sheets carry no dates to derive it from. A sheet column
with no field here lands in `extra` as label -> value, so a milestone that
tracks something else still shows it without a migration. Details and
approval steps are `MilestoneProcessItem` rows, edited in place on the tab.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [approval_items](attributes/approval_items.md) | - |
| [completed_on](attributes/completed_on.md) | - |
| [detail_items](attributes/detail_items.md) | - |
| [due_date](attributes/due_date.md) | - |
| [extra](attributes/extra.md) | - |
| [milestone](attributes/milestone.md) | - |
| [name](attributes/name.md) | - |
| [notes](attributes/notes.md) | - |
| [pic](attributes/pic.md) | - |
| [seq](attributes/seq.md) | - |
| [status](attributes/status.md) | - |
| [status_note](attributes/status_note.md) | - |

## Methods

| Method | Description |
| :--- | :--- |
| [clean](methods/clean.md) | - |
| [save](methods/save.md) | - |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |
| `Status` | - |
