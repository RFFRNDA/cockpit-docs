# is_overdue

Tanggal pakai yang ditunggu sudah lewat.

## Definition

- **Type:** Attribute
- **Namespace:** `pinishi.models`
- **Class:** `PurchasingPlan`

## Remarks

Yang menentukan **bukan** barangnya melainkan ada tidaknya tanggal yang
tercatat: material yang sudah di galangan tapi belum dicatat tetap
terhitung telat, dan itu memang yang perlu terlihat.

Batch bertahap telat begitu satu pengiriman yang belum tiba melewati
tanggal pakainya, dan berhenti telat saat semua yang tanggalnya lewat
sudah tiba (`next_used_date`).
