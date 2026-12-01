# Attributes (Investor)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [company_name](company_name.md) | - | Nama perusahaan opsional milik investor. |
| [created_at](created_at.md) | - | Timestamp waktu pembuatan profil investor secara otomatis. |
| [DEFAULT_WALLET_CURRENCY](DEFAULT_WALLET_CURRENCY.md) | - | Konstanta kode mata uang bawaan `'USD'` untuk inisialisasi `wallet_currency` investor baru. |
| [investor_type](investor_type.md) | - | Kategori investor berdasarkan `INVESTOR_TYPES` dengan nilai bawaan 'RETAIL'. |
| [INVESTOR_TYPES](INVESTOR_TYPES.md) | - | Daftar pilihan kategori investor (`RETAIL`, `INSTITUTIONAL`, `BANK`, `VENDOR`). |
| [KYC_CHOICES](KYC_CHOICES.md) | - | Daftar pilihan status verifikasi KYC investor (`UNVERIFIED`, `PENDING`, `VERIFIED`). |
| [kyc_status](kyc_status.md) | - | Status verifikasi KYC investor saat ini dengan nilai bawaan 'UNVERIFIED'. |
| [user](user.md) | - | Relasi OneToOne ke model user autentikasi (`AUTH_USER_MODEL`) yang memiliki profil investor. |
| [wallet_balance](wallet_balance.md) | - | Properti yang menghitung saldo wallet investor dari penjumlahan seluruh baris `wallet_entries` terkait. |
| [wallet_currency](wallet_currency.md) | - | Relasi ForeignKey ke `currency.models.Currency` yang menetapkan satu mata uang tetap untuk seluruh mutasi wallet investor. |
