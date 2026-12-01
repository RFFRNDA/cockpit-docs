# Attributes (FacilityCollateral)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [amount](amount.md) | - | DecimalField nilai agunan fasilitas kredit dengan validasi tidak negatif. |
| [expiry_date](expiry_date.md) | - | DateField opsional tanggal kedaluwarsa agunan fasilitas. |
| [facility](facility.md) | - | OneToOneField (`CASCADE`) ke `Facility` yang memiliki agunan ini. |
