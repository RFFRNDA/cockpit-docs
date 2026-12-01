# FromEntityPage

An old per-entity page address, sent to the same tab of the one Cash Flow page.

## Definition

- **Type:** Class
- **Namespace:** `finance.views`
- **Bases:** `RedirectView`

```python
class FromEntityPage
```

## Remarks

The entity id is dropped, the query string kept: shared links carry their
date range and center chips.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [permanent](attributes/permanent.md) | Penanda bahwa redirect dari URL entitas lama bersifat permanen (`True`). |
| [query_string](attributes/query_string.md) | Penanda agar query string pada tautan lama tetap diteruskan saat redirect (`True`). |

## Methods

| Method | Description |
| :--- | :--- |
| [get_redirect_url](methods/get_redirect_url.md) | Mengembalikan URL tujuan redirect melalui `super().get_redirect_url()` tanpa meneruskan argumen entitas. |
