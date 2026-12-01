# Attributes (CollectionPaper)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [collection](collection.md) | - | ForeignKey (`CASCADE`) ke `Collection` pemilik catatan kelengkapan berkas penagihan. |
| [happened_on](happened_on.md) | - | DateField tanggal berkas penagihan mencapai tahapan tersebut. |
| [objects](objects.md) | - | Manager default `CollectionPaper` berbasis `GuardedQuerySet`. |
| [paper](paper.md) | - | CharField kunci jenis berkas penagihan sesuai daftar `CollectionPaper.PAPERS`. |
| [PAPERS](PAPERS.md) | - | Tuple pasangan `(key, label)` jenis berkas penagihan pelanggan (`tax_invoice`, `handover`, `received`). |
