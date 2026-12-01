# MilestonePayment

Model yang mencatat termin pembayaran milestone dari `EscrowAccount` beserta keterkaitannya ke `Package` dan `TaskRegister`.

## Definition

- **Type:** Class
- **Namespace:** `escrow.models`
- **Bases:** `models.Model`

```python
class MilestonePayment
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [amount](attributes/amount.md) | Nominal dana yang dialokasikan untuk pembayaran milestone. |
| [created_at](attributes/created_at.md) | Timestamp waktu pembuatan catatan milestone pembayaran secara otomatis. |
| [escrow_account](attributes/escrow_account.md) | Relasi ForeignKey ke `EscrowAccount` yang menanggung pembayaran milestone. |
| [milestone_name](attributes/milestone_name.md) | Nama label milestone pembayaran. |
| [package](attributes/package.md) | Relasi ForeignKey opsional ke `investment_marketplace.models.Package` yang dibayar oleh milestone ini dengan perilaku `SET_NULL`. |
| [status](attributes/status.md) | Status proses verifikasi dan pencairan milestone berdasarkan `STATUS_CHOICES` dengan nilai bawaan 'PENDING'. |
| [STATUS_CHOICES](attributes/STATUS_CHOICES.md) | Daftar pilihan status pembayaran milestone (`PENDING`, `VERIFIED`, `APPROVED`, `DISBURSED`, `REJECTED`). |
| [task_register](attributes/task_register.md) | Relasi ForeignKey opsional ke `pinishi.models.TaskRegister` terkait dengan perilaku `SET_NULL`. |
| [updated_at](attributes/updated_at.md) | Timestamp waktu pembaruan terakhir data milestone pembayaran secara otomatis. |

## Methods

| Method | Description |
| :--- | :--- |
| [clean](methods/clean.md) | Memvalidasi bahwa `package` yang ditautkan berasal dari `investment_project` yang sama dengan `escrow_account`. |
