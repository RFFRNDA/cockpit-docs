# WorkflowNode

Model satu node tahapan pada `WorkflowTemplate` beserta urutan, bobot progres, ikon, warna, dan pemetaan stage.

## Definition

- **Type:** Class
- **Namespace:** `project_finance.models`
- **Bases:** `models.Model`

```python
class WorkflowNode
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [code](attributes/code.md) | CharField kode identifikasi node di dalam satu template workflow. |
| [color](attributes/color.md) | CharField warna tampilan node workflow (default `'blue'`). |
| [estimated_days](attributes/estimated_days.md) | IntegerField estimasi jumlah hari pengerjaan node (default `0`). |
| [icon](attributes/icon.md) | CharField opsional nama ikon tampilan node workflow. |
| [name](attributes/name.md) | CharField nama tahapan node workflow. |
| [sequence](attributes/sequence.md) | PositiveIntegerField nomor urut tahapan node di dalam template. |
| [stage](attributes/stage.md) | CharField opsional pilihan `StageType` untuk pemetaan stage dashboard item. |
| [weight](attributes/weight.md) | FloatField bobot kontribusi progres node (default `0`). |
| [workflow](attributes/workflow.md) | ForeignKey (`CASCADE`) ke `WorkflowTemplate` pemilik node ini. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi urutan default berdasarkan `sequence` serta `unique_together` pada `workflow` dan `code`. |
