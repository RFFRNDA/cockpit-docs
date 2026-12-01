# SearchLog

One search someone ran, and how many rows came back.

## Definition

- **Type:** Class
- **Namespace:** `price_reference.models`
- **Bases:** `models.Model`

```python
class SearchLog
```

## Remarks

This is the only way to find out how much of what people look for is not in
the purchase history at all. Asking that question directly gets an estimate;
counting the searches that returned nothing gets a number. It records the
text typed and the size of the answer, not who typed it, because the
question is about coverage rather than about people.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [query](attributes/query.md) | Teks kueri pencarian komponen yang dimasukkan oleh pengguna. |
| [result_count](attributes/result_count.md) | Jumlah baris hasil pencarian yang dikembalikan untuk kueri tersebut. |
| [searched_at](attributes/searched_at.md) | Timestamp waktu dilakukannya pencarian. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |
