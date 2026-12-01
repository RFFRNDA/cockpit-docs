# Attributes (Facility)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [currency](currency.md) | - | ForeignKey (`PROTECT`) ke `Currency` untuk mata uang fasilitas kredit. |
| [is_idr](is_idr.md) | - | Property boolean yang bernilai `True` jika mata uang fasilitas ini adalah IDR. |
| [label](label.md) | - | The facility as every list and message names it, since two may share a name: `BTN IDR`. |
| [name](name.md) | - | CharField nama fasilitas kredit sebagaimana dicatat Treasury. |
