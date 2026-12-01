# StatusScope

Which APs a table lists by how their money went out: Not paid until the reader picks another.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.views`
- **Bases:** `ChoiceScope`

```python
class StatusScope(param, *, choices, default, aliases=None, none_found='', **kwargs)
```

## Methods

| Method | Description |
| :--- | :--- |
| [apply](methods/apply.md) | Menyaring queryset `APEntry` berdasarkan `payment_status` yang dipetakan oleh pilihan `STATUS_PICKS`. |
