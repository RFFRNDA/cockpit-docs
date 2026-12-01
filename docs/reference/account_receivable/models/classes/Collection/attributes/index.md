# Attributes (Collection)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [expected_amount](expected_amount.md) | - | DecimalField opsional perkiraan nominal kas masuk menurut Treasury. |
| [expected_on](expected_on.md) | - | DateField opsional perkiraan tanggal kas masuk menurut Treasury. |
| [invoice](invoice.md) | - | OneToOneField (`DO_NOTHING`, `db_constraint=False`) ke `Invoice` melalui `move_id` ERP. |
| [objects](objects.md) | - | Manager default `Collection` berbasis `GuardedQuerySet`. |
| [paper_dates](paper_dates.md) | - | `[(paper key, label, date or None)]` for every paper of `CollectionPaper.PAPERS`, in that order. |
| [person_in_charge](person_in_charge.md) | - | ForeignKey opsional (`SET_NULL`) ke model user penanggung jawab penagihan dokumen. |
| [risk](risk.md) | - | CharField opsional pilihan `Collection.Risk` untuk tingkat risiko ketertagihan piutang. |
