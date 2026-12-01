# SCMProjectRequirement

NEW LINKAGE MODEL: Connects structural components to be prepared for the project by dynamically bridging pinishi.Project, pinishi.TaskRegister, and scm.MaterialCatalog.

## Definition

- **Type:** Class
- **Namespace:** `scm.models`
- **Bases:** `models.Model`

```python
class SCMProjectRequirement
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [component](attributes/component.md) | - |
| [dynamic_order_deadline](attributes/dynamic_order_deadline.md) | Calculates the exact date a PO must be placed based on the selected vendor's lead time and the target engineering schedule. |
| [lead_time_drift_warning](attributes/lead_time_drift_warning.md) | True if the current date is past or equal to the dynamic_order_deadline. |
| [project](attributes/project.md) | - |
| [purchasing_plan_track](attributes/purchasing_plan_track.md) | - |
| [quantity_required](attributes/quantity_required.md) | - |
| [selected_vendor_route](attributes/selected_vendor_route.md) | - |
| [status](attributes/status.md) | - |
| [STATUS_CHOICES](attributes/STATUS_CHOICES.md) | - |
| [target_arrival_date](attributes/target_arrival_date.md) | - |
| [wbs_task](attributes/wbs_task.md) | - |

## Methods

| Method | Description |
| :--- | :--- |
| [clean](methods/clean.md) | The task, plan and route must belong to this requirement's project and component. |
| [save](methods/save.md) | - |
| [selected_bids](methods/selected_bids.md) | Bids from the vendor of the selected route, the one record of which vendor was chosen. |
