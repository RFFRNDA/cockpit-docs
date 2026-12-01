# audit_prefetch

Tuple relasi (`vendor`, `erp_payments`) yang di-prefetch oleh `audit.batch` sebelum penghapusan AP agar log audit tidak memicu query tambahan.

## Definition

- **Type:** Attribute
- **Namespace:** `account_payable.models`
- **Class:** `APEntry`
