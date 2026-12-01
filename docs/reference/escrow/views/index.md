# escrow.views

View dashboard Escrow serta aksi verifikasi milestone dan persetujuan Disbursement pembayaran ke vendor.

## Definition

- **Type:** Module
- **Module:** Escrow
- **Namespace:** `escrow.views`

## Classes

| Class | Description |
| :--- | :--- |
| [ApproveMilestonePaymentView](classes/ApproveMilestonePaymentView/index.md) | Release a milestone's amount from escrow. The package it pays for reads DISBURSED through its FK. |
| [EscrowDashboardView](classes/EscrowDashboardView/index.md) | TemplateView yang menampilkan dashboard Escrow berisi daftar akun Escrow dengan saldo teranotasi, milestone pembayaran, dan riwayat transaksi. |
| [VerifyMilestoneView](classes/VerifyMilestoneView/index.md) | View POST untuk memverifikasi milestone pembayaran yang berstatus `'PENDING'` menjadi `'VERIFIED'`. |

## Functions

| Function | Description |
| :--- | :--- |
| [get_admin_user](functions/get_admin_user.md) | Mengambil satu akun `CustomUser` sebagai fallback penyetuju dengan prioritas superuser, lalu staff, lalu user pertama. |
