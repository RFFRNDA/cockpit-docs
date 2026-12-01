# activities_in_order

Aktivitas batch ini menurut urutan dicatat.

## Definition

- **Type:** Attribute
- **Namespace:** `pinishi.models`
- **Class:** `PurchasingPlan`

## Remarks

Relasinya tidak punya urutan bawaan, jadi tanpa ini urutan baris bisa
berganti antar-muat. Diurutkan di Python supaya cache prefetch tetap
terpakai; `Meta.ordering` akan menerbitkan migrasi.
