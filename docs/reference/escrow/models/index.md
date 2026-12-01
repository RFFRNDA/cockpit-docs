# escrow.models

Model Django dan ekspresi agregasi ledger untuk akun Escrow campaign, milestone pembayaran, transaksi Escrow, dan persetujuan pembayaran.

## Definition

- **Type:** Module
- **Module:** Escrow
- **Namespace:** `escrow.models`

## Classes

| Class | Description |
| :--- | :--- |
| [EscrowAccount](classes/EscrowAccount/index.md) | One campaign's escrow pool. Its balance is read from `EscrowTransaction`, never stored. |
| [EscrowTransaction](classes/EscrowTransaction/index.md) | Model buku besar yang mencatat setiap arus masuk, keluar, atau penyesuaian dana pada `EscrowAccount`. |
| [MilestonePayment](classes/MilestonePayment/index.md) | Model yang mencatat termin pembayaran milestone dari `EscrowAccount` beserta keterkaitannya ke `Package` dan `TaskRegister`. |
| [PaymentApproval](classes/PaymentApproval/index.md) | Model catatan audit persetujuan pembayaran milestone beserta penyetuju, waktu, dan komentarnya. |

## Attributes

| Attribute | Description |
| :--- | :--- |
| [LEDGER_SUM](attributes/LEDGER_SUM.md) | Ekspresi agregasi SQL `Sum` yang menjumlahkan `amount` transaksi Escrow dengan nilai negatif untuk jenis di `EscrowTransaction.OUTFLOWS`. |
