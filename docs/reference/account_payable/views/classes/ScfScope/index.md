# ScfScope

Which APs a table lists by whether they are SCF (`services.scf`): the two picks hold every AP between them.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.views`
- **Bases:** `ChoiceScope`

```python
class ScfScope(param, *, choices, default, aliases=None, none_found='', **kwargs)
```

## Methods

| Method | Description |
| :--- | :--- |
| [apply](methods/apply.md) | Menyaring queryset `APEntry` berdasarkan status SCF (`scf` atau `non_scf`) menggunakan `services.scf.among()`. |
