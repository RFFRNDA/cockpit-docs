# Investor

Model profil investor yang menyimpan relasi pengguna, mata uang wallet, status KYC, tipe investor, dan nama perusahaan.

## Definition

- **Type:** Class
- **Namespace:** `investment_marketplace.models`
- **Bases:** `models.Model`

```python
class Investor
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [company_name](attributes/company_name.md) | Nama perusahaan opsional milik investor. |
| [created_at](attributes/created_at.md) | Timestamp waktu pembuatan profil investor secara otomatis. |
| [DEFAULT_WALLET_CURRENCY](attributes/DEFAULT_WALLET_CURRENCY.md) | Konstanta kode mata uang bawaan `'USD'` untuk inisialisasi `wallet_currency` investor baru. |
| [investor_type](attributes/investor_type.md) | Kategori investor berdasarkan `INVESTOR_TYPES` dengan nilai bawaan 'RETAIL'. |
| [INVESTOR_TYPES](attributes/INVESTOR_TYPES.md) | Daftar pilihan kategori investor (`RETAIL`, `INSTITUTIONAL`, `BANK`, `VENDOR`). |
| [KYC_CHOICES](attributes/KYC_CHOICES.md) | Daftar pilihan status verifikasi KYC investor (`UNVERIFIED`, `PENDING`, `VERIFIED`). |
| [kyc_status](attributes/kyc_status.md) | Status verifikasi KYC investor saat ini dengan nilai bawaan 'UNVERIFIED'. |
| [user](attributes/user.md) | Relasi OneToOne ke model user autentikasi (`AUTH_USER_MODEL`) yang memiliki profil investor. |
| [wallet_balance](attributes/wallet_balance.md) | Properti yang menghitung saldo wallet investor dari penjumlahan seluruh baris `wallet_entries` terkait. |
| [wallet_currency](attributes/wallet_currency.md) | Relasi ForeignKey ke `currency.models.Currency` yang menetapkan satu mata uang tetap untuk seluruh mutasi wallet investor. |

## Methods

| Method | Description |
| :--- | :--- |
| [save](methods/save.md) | Mengisi `wallet_currency` dengan mata uang bawaan `DEFAULT_WALLET_CURRENCY` bila belum ditentukan sebelum menyimpan profil investor. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Metadata Django model `Investor` yang mengarahkan nama tabel database ke `investment_portfolio_investor`. |
