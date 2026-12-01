# ControlAccount

Satu baris IPP (`budget_lines`) di budget aktif, atau wadah dokumen yang belum terpetakan.

## Definition

- **Type:** Class
- **Namespace:** `budget_cash.models`
- **Bases:** `models.Model`

```python
class ControlAccount
```

## Remarks

Satu baris IPP di ERP berisi satu pekerjaan WBS dengan satu pos biaya, jadi
baris itu yang jadi unit kontrol. Dokumen yang tidak bisa ditempelkan ke baris
IPP mana pun tidak dibagi ke baris lain: ia ditampung di wadah `unallocated_wbs`
(punya WBS, tapi WBS itu punya lebih dari satu baris IPP atau tidak punya sama
sekali) atau `unallocated_project` (tanpa WBS). Membaginya prorata akan
mengubah angka overrun baris lain, dan itu keputusan Project Control.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [addition_idr](attributes/addition_idr.md) | - |
| [code](attributes/code.md) | - |
| [description](attributes/description.md) | - |
| [erp_budget_id](attributes/erp_budget_id.md) | - |
| [erp_budget_line_id](attributes/erp_budget_line_id.md) | - |
| [erp_used_idr](attributes/erp_used_idr.md) | - |
| [erp_wbs_id](attributes/erp_wbs_id.md) | - |
| [ipp_idr](attributes/ipp_idr.md) | - |
| [is_sample](attributes/is_sample.md) | Sits on a WBS node a seeder made (`seed_budget_cash_demo`): no ERP record behind it to read. |
| [is_unallocated](attributes/is_unallocated.md) | - |
| [kind](attributes/kind.md) | - |
| [KIND_CHOICES](attributes/KIND_CHOICES.md) | - |
| [KIND_IPP_LINE](attributes/KIND_IPP_LINE.md) | - |
| [KIND_UNALLOCATED_PROJECT](attributes/KIND_UNALLOCATED_PROJECT.md) | - |
| [KIND_UNALLOCATED_WBS](attributes/KIND_UNALLOCATED_WBS.md) | - |
| [label](attributes/label.md) | - |
| [objects](attributes/objects.md) | - |
| [project](attributes/project.md) | - |
| [switched_idr](attributes/switched_idr.md) | - |
| [synced_at](attributes/synced_at.md) | - |

## Methods

| Method | Description |
| :--- | :--- |
| [attach_wbs_nodes](methods/attach_wbs_nodes.md) | Fill `wbs_node` of `accounts`, all of project `project_id`, from one query. |
| [wbs_node](methods/wbs_node.md) | The WBS node of this project whose ERP id is `erp_wbs_id`, or None until the WBS sync brought it. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |
