# Classes (escrow.models)

| Class | Description |
| :--- | :--- |
| [EscrowAccount](EscrowAccount/index.md) | One campaign's escrow pool. Its balance is read from `EscrowTransaction`, never stored. |
| [EscrowTransaction](EscrowTransaction/index.md) | Model buku besar yang mencatat setiap arus masuk, keluar, atau penyesuaian dana pada `EscrowAccount`. |
| [MilestonePayment](MilestonePayment/index.md) | Model yang mencatat termin pembayaran milestone dari `EscrowAccount` beserta keterkaitannya ke `Package` dan `TaskRegister`. |
| [PaymentApproval](PaymentApproval/index.md) | Model catatan audit persetujuan pembayaran milestone beserta penyetuju, waktu, dan komentarnya. |
