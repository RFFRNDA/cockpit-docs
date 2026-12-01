# get_page_obj

Helper paginasi untuk memotong queryset atau list menjadi objek halaman `Paginator` dengan opsi reuse `count`.

## Definition

- **Type:** Function
- **Namespace:** `gl_analytics.views`

```python
def get_page_obj(request, queryset_or_list, page_size=20, param_name='page', count=None)
```

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |
| `queryset_or_list` | - | - |
| `page_size` | - | `20` |
| `param_name` | - | `'page'` |
| `count` | - | `None` |
