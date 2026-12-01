# Attributes (FacilityPayment)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [facility](facility.md) | - | Relasi foreign key ke `finance.Facility` yang digunakan oleh metode pembayaran ini. |
| [method](method.md) | - | Relasi one-to-one ke `PaymentMethod` yang memilih penarikan fasilitas. |
