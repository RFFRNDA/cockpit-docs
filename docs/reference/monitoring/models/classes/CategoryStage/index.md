# CategoryStage

Model definisi tahapan proses berurutan yang dimiliki suatu `Category`.

## Definition

- **Type:** Class
- **Namespace:** `monitoring.models`
- **Bases:** `models.Model`

```python
class CategoryStage
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [category](attributes/category.md) | FK ke `Category` pemilik tahap proses ini. |
| [order](attributes/order.md) | Urutan langkah tahap di dalam kategori. |
| [stage_name](attributes/stage_name.md) | Nama tahapan proses pada kategori. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi `Meta` yang mengurutkan tahap menurut `order` dan mewajibkan keunikan pasangan `category` dan `stage_name`. |
