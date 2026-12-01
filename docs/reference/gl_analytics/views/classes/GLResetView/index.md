# GLResetView

Class-based view POST untuk menyetel ulang data GL ke kondisi bawaan melalui management command `seed_gl_data`.

## Definition

- **Type:** Class
- **Namespace:** `gl_analytics.views`
- **Bases:** `View`

```python
class GLResetView
```

## Methods

| Method | Description |
| :--- | :--- |
| [post](methods/post.md) | Menjalankan command `seed_gl_data` untuk mereset data GL lalu mengalihkan kembali ke dashboard GL. |
