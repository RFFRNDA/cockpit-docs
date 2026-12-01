# agent_source

Tautan sumber di kartu laporan agent: tab, halaman, dan baris yang tepat.

## Definition

- **Type:** Function
- **Namespace:** `pinishi.views`

```python
def agent_source(request, project_id, kind, row_id)
```

## Remarks

Halamannya dihitung saat tautan diklik, jadi baris yang bergeser atau selesai
sesudah kartunya digambar tetap mendarat di tempat yang benar.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |
| `project_id` | - | - |
| `kind` | - | - |
| `row_id` | - | - |
