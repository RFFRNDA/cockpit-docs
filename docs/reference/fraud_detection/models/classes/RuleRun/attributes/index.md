# Attributes (RuleRun)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [rule_key](rule_key.md) | - | CharField kunci aturan deteksi yang berjalan tuntas dalam satu `ScanRun`. |
| [scan](scan.md) | - | ForeignKey (`CASCADE`) ke `ScanRun` induk pelaksanaan aturan ini. |
