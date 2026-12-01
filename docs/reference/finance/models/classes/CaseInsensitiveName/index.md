# CaseInsensitiveName

The lookup of a model whose `name` Treasury types and that name is its identity: any case and any spacing is the same row. The model declares `name` and a unique constraint on its lower-cased name; this is the part that reads it. A name is kept with one space between words whoever saves it, the admin included, so what `find` looks for is what is stored.

## Definition

- **Type:** Class
- **Namespace:** `finance.models`

```python
class CaseInsensitiveName
```

## Methods

| Method | Description |
| :--- | :--- |
| [clean](methods/clean.md) | Menormalisasi `self.name` lewat `clean_name` sebelum memanggil `super().clean()`. |
| [clean_name](methods/clean_name.md) | `name` as it is kept: one space between words, none at either end. |
| [find](methods/find.md) | The row `name` stands for, or None. Makes nothing. |
| [key](methods/key.md) | What makes two names one row, for code that compares names itself. |
| [lookalikes](methods/lookalikes.md) | `[(name, [names it looks like])]`: each of `names` (each once, as `named` would make it) that is no row yet and is alike a row that exists, or alike a name before it in `names`, the closest first. A pair of new names is one question, asked of the later one. |
| [lookalikes_of](methods/lookalikes_of.md) | The names a typed `name` looks like, or `[]` when it is a row already or looks like none. |
| [named](methods/named.md) | The row `name` stands for, made when none has it; None for a blank name. |
| [save](methods/save.md) | Menormalisasi `self.name` lewat `clean_name` sebelum memanggil `super().save()`. |
