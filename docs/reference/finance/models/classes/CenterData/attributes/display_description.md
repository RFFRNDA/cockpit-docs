# display_description

Keterangan apa adanya.

## Definition

- **Type:** Attribute
- **Namespace:** `finance.models`
- **Class:** `CenterData`

## Remarks

Property, bukan pembacaan langsung ``description``, supaya ketiga kolom
yang digambar daftar center tetap satu keluarga -- dan supaya`with_display_columns` punya sesuatu untuk ditiru. Sebelum migrasi 0021
ia harus mengosongkan diri saat isinya baru saja naik jadi nama center di
kolom sebelahnya.
