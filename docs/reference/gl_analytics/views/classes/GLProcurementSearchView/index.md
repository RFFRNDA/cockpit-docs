# GLProcurementSearchView

Class-based API view untuk mencari hingga 100 baris `GLEntry` berdasarkan kata kunci pada kolom `label`.

## Definition

- **Type:** Class
- **Namespace:** `gl_analytics.views`
- **Bases:** `View`

```python
class GLProcurementSearchView
```

## Methods

| Method | Description |
| :--- | :--- |
| [get](methods/get.md) | Mengembalikan JSON berisi maksimal 100 entri `GLEntry` yang kolom `label`-nya cocok dengan parameter `q`. |
