# GLAnalyticsTableApiView

Class-based API view yang mengembalikan data tabel berpaginasi dalam JSON untuk anomali dan temuan GL.

## Definition

- **Type:** Class
- **Namespace:** `gl_analytics.views`
- **Bases:** `View`

```python
class GLAnalyticsTableApiView
```

## Methods

| Method | Description |
| :--- | :--- |
| [get](methods/get.md) | Menangani GET untuk mengembalikan payload JSON berpaginasi sesuai parameter `type` (`duplicates`, `invalid_dc`, `fraud_duplicates`, `high_value`, atau `weekend_postings`). |
