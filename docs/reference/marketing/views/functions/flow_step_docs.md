# flow_step_docs

Ringkasan tiap langkah flow dari task Schedule dan dokumennya, untuk tab Flow Pra-Kontrak.

## Definition

- **Type:** Function
- **Namespace:** `marketing.views`

```python
def flow_step_docs(project)
```

## Remarks

Tab Flow hanya membaca; task diisi di Schedule. Status langkah: Selesai kalau semua
task-nya selesai, Berjalan kalau ada yang sudah dimulai, Belum selain itu. Langkah
sekarang adalah langkah pertama yang belum Selesai, hanya kalau ada task bertahap.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `project` | - | - |
