# Methods (CaseInsensitiveName)

| Method | Description |
| :--- | :--- |
| [clean](clean.md) | Menormalisasi `self.name` lewat `clean_name` sebelum memanggil `super().clean()`. |
| [clean_name](clean_name.md) | `name` as it is kept: one space between words, none at either end. |
| [find](find.md) | The row `name` stands for, or None. Makes nothing. |
| [key](key.md) | What makes two names one row, for code that compares names itself. |
| [lookalikes](lookalikes.md) | `[(name, [names it looks like])]`: each of `names` (each once, as `named` would make it) that is no row yet and is alike a row that exists, or alike a name before it in `names`, the closest first. A pair of new names is one question, asked of the later one. |
| [lookalikes_of](lookalikes_of.md) | The names a typed `name` looks like, or `[]` when it is a row already or looks like none. |
| [named](named.md) | The row `name` stands for, made when none has it; None for a blank name. |
| [save](save.md) | Menormalisasi `self.name` lewat `clean_name` sebelum memanggil `super().save()`. |
