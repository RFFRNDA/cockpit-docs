# Attributes (WorkflowNode)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [code](code.md) | - | CharField kode identifikasi node di dalam satu template workflow. |
| [color](color.md) | - | CharField warna tampilan node workflow (default `'blue'`). |
| [estimated_days](estimated_days.md) | - | IntegerField estimasi jumlah hari pengerjaan node (default `0`). |
| [icon](icon.md) | - | CharField opsional nama ikon tampilan node workflow. |
| [name](name.md) | - | CharField nama tahapan node workflow. |
| [sequence](sequence.md) | - | PositiveIntegerField nomor urut tahapan node di dalam template. |
| [stage](stage.md) | - | CharField opsional pilihan `StageType` untuk pemetaan stage dashboard item. |
| [weight](weight.md) | - | FloatField bobot kontribusi progres node (default `0`). |
| [workflow](workflow.md) | - | ForeignKey (`CASCADE`) ke `WorkflowTemplate` pemilik node ini. |
