# kirim_sejak

`kirim`, except None when `penerima` was already sent this `notice` for `url` at or after `sejak`, read or not.

## Definition

- **Type:** Function
- **Namespace:** `inbox.api`

```python
def kirim_sejak(penerima, notice, url='', *, sejak, **values)
```

## Remarks

For a notice about a moment (a deadline passing): it is made once per moment, and not again because the person
opened it and the thing it asks for is still undone.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `penerima` | - | - |
| `notice` | - | - |
| `url` | - | `''` |
| `sejak` | - | - |
| `values` | - | `{}` |
