# EscrowAccount

One campaign's escrow pool. Its balance is read from `EscrowTransaction`, never stored.

## Definition

- **Type:** Class
- **Namespace:** `escrow.models`
- **Bases:** `models.Model`

```python
class EscrowAccount
```

## Remarks

`balance` and `held_amount` used to be columns: views added to and
subtracted from `balance` beside the ledger rows, and nothing wrote`held_amount` except seed data.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [balance](attributes/balance.md) | The sum of the ledger's signed amounts. |
| [created_at](attributes/created_at.md) | Timestamp waktu pembuatan akun Escrow secara otomatis. |
| [held_amount](attributes/held_amount.md) | Milestone payments approved and not yet released. |
| [investment_project](attributes/investment_project.md) | Relasi OneToOne ke `InvestmentProject` pemilik akun Escrow. |
| [status](attributes/status.md) | Status operasional akun Escrow berdasarkan `STATUS_CHOICES` dengan nilai bawaan 'ACTIVE'. |
| [STATUS_CHOICES](attributes/STATUS_CHOICES.md) | Daftar pilihan status akun Escrow (`ACTIVE`, `SUSPENDED`, `CLOSED`). |

## Methods

| Method | Description |
| :--- | :--- |
| [release](methods/release.md) | Pay `milestone` out of this account, checked against the ledger balance. |
