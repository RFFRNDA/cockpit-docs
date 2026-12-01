# InstrumentChoice

The instrument chips, with `none` for the APs that have no instrument, which is not the same as any.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.views`
- **Bases:** `Choice`

```python
class InstrumentChoice(param, *, choices=None, related_model=None, max_options=None, none_found='', **kwargs)
```

## Methods

| Method | Description |
| :--- | :--- |
| [apply](methods/apply.md) | Menyaring queryset `APEntry` berdasarkan nama instrumen terpilih, termasuk nilai `'none'` untuk AP tanpa instrumen. |
