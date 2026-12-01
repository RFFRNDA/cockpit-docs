# Attributes (Settlement)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [amount](amount.md) | - | DecimalField nilai penyelesaian dalam IDR yang bertanda sesuai sisi baris piutang. |
| [counterpart_date](counterpart_date.md) | - | DateField opsional tanggal dokumen lawan yang merekonsiliasi baris piutang. |
| [counterpart_number](counterpart_number.md) | - | CharField opsional nomor dokumen lawan pada rekonsiliasi. |
| [date](date.md) | - | DateField tanggal terbaru dari kedua baris yang menjadi tanggal berlakunya penyelesaian. |
| [kind](kind.md) | - | CharField pilihan `Settlement.Kind` untuk jenis sumber penyelesaian atau pelunasan. |
| [line](line.md) | - | ForeignKey (`CASCADE`) ke `ReceivableLine` yang terkena rekonsiliasi ini. |
| [objects](objects.md) | - | Manager default `Settlement` berbasis `GuardedQuerySet`. |
| [reconcile_id](reconcile_id.md) | - | IntegerField opsional ID rekonsiliasi parsial di ERP (null bila pelunasan tanpa padanan). |
