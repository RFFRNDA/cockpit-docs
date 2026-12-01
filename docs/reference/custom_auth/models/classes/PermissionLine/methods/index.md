# Methods (PermissionLine)

| Method | Description |
| :--- | :--- |
| [by_key](by_key.md) | `lines` as a map from key to the lines on it, in the order given: the shape `can()` reads. |
| [clean](clean.md) | Memvalidasi bahwa kombinasi app dan scope terdaftar di custom_auth.scopes apabila scope diisi. |
| [key_fields](key_fields.md) | Lookup kwargs for the rows on exactly `key`: `rows.filter(**PermissionLine.key_fields(key))`. |
