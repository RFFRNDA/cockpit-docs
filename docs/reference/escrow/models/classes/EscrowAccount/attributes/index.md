# Attributes (EscrowAccount)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [balance](balance.md) | - | The sum of the ledger's signed amounts. |
| [created_at](created_at.md) | - | Timestamp waktu pembuatan akun Escrow secara otomatis. |
| [held_amount](held_amount.md) | - | Milestone payments approved and not yet released. |
| [investment_project](investment_project.md) | - | Relasi OneToOne ke `InvestmentProject` pemilik akun Escrow. |
| [status](status.md) | - | Status operasional akun Escrow berdasarkan `STATUS_CHOICES` dengan nilai bawaan 'ACTIVE'. |
| [STATUS_CHOICES](STATUS_CHOICES.md) | - | Daftar pilihan status akun Escrow (`ACTIVE`, `SUSPENDED`, `CLOSED`). |
