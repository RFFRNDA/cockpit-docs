# UsernameWord

A word of usernames that is not a person's name: a post (`kadiv`), a unit (`sc`), an abbreviation (`adm`).

## Definition

- **Type:** Class
- **Namespace:** `custom_auth.models`
- **Bases:** `models.Model`

```python
class UsernameWord
```

## Remarks

Read only when someone has no full name, to make their username readable (`clean_username`). A username read
wrongly is fixed with a row here, not by editing the account.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [before_name](attributes/before_name.md) | - |
| [word](attributes/word.md) | - |
| [written](attributes/written.md) | - |

## Methods

| Method | Description |
| :--- | :--- |
| [save](methods/save.md) | - |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |
