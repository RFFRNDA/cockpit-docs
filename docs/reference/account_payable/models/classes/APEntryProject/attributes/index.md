# Attributes (APEntryProject)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [entry](entry.md) | - | Relasi foreign key ke `APEntry` yang dibebankan ke proyek terkait. |
| [objects](objects.md) | - | Manager bawaan `APEntryProject` yang menggunakan `GuardedQuerySet`. |
| [project](project.md) | - | Relasi foreign key ke `Project` tujuan pembebanan `APEntry`. |
