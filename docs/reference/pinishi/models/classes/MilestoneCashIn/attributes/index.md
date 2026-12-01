# Attributes (MilestoneCashIn)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [actual_amount](actual_amount.md) | - | Nominal realisasi cash-in aktual dari milestone (`Cash-in actual`). |
| [Currency](Currency.md) | - | Referensi ke kelas enum `Currency` untuk pilihan mata uang. |
| [currency](currency_2.md) | - | Kode mata uang (`IDR`, `USD`, atau `EUR`) untuk nilai `plan_amount` dan `actual_amount`. |
| [milestone](milestone.md) | - | Relasi `OneToOneField` ke baris milestone pada `TaskRegister`. |
| [plan_amount](plan_amount.md) | - | Nominal rencana cash-in milestone (`Cash-in plan`). |
