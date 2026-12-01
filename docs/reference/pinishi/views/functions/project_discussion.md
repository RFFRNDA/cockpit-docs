# project_discussion

Isi log kartu Diskusi, dibaca ulang skrip kartunya tiap beberapa detik.

## Definition

- **Type:** Function
- **Namespace:** `pinishi.views`

```python
def project_discussion(request, project_id)
```

## Remarks

`no_cache` dengan ETag: browser bertanya tiap kali, tapi selama tidak ada
yang berubah jawabannya 304 tanpa badan (md_files/design/08 §1a).

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |
| `project_id` | - | - |
