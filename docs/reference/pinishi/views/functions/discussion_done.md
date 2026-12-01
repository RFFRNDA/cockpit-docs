# discussion_done

Jawaban sesudah pesan disimpan.

## Definition

- **Type:** Function
- **Namespace:** `pinishi.views`

```python
def discussion_done(request, project_id, status=204)
```

## Remarks

Permintaan `fetch` cukup diberi status; navigasi biasa dipulangkan ke kartu
Diskusi, bukan ke atas halaman (md_files/design/13).

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |
| `project_id` | - | - |
| `status` | - | `204` |
