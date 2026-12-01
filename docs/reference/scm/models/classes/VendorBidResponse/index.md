# VendorBidResponse

Captures the quotation details submitted by a vendor for a specific project requirement, based on the Vendor Candidate Matrix.

## Definition

- **Type:** Class
- **Namespace:** `scm.models`
- **Bases:** `models.Model`

```python
class VendorBidResponse
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [bidding_round](attributes/bidding_round.md) | Relasi ForeignKey ke `ProcurementBiddingRound` tempat penawaran diajukan. |
| [is_selected_by_yard](attributes/is_selected_by_yard.md) | Whether the requirement's selected route is this bid's vendor. |
| [offered_currency](attributes/offered_currency.md) | Kode mata uang tiga huruf dari harga penawaran vendor. |
| [offered_lead_time_days](attributes/offered_lead_time_days.md) | Estimasi lead time pengiriman ke galangan dalam hari yang dijamin vendor. |
| [offered_unit_price](attributes/offered_unit_price.md) | Harga satuan yang ditawarkan oleh vendor pada penawaran ini. |
| [requirement](attributes/requirement.md) | Relasi ForeignKey ke `SCMProjectRequirement` yang ditawar oleh vendor. |
| [submitted_at](attributes/submitted_at.md) | Timestamp waktu pengajuan atau pembaruan terakhir penawaran vendor. |
| [vendor](attributes/vendor.md) | Relasi ForeignKey ke `Vendor` yang mengirimkan penawaran. |
| [vendor_remarks](attributes/vendor_remarks.md) | Catatan tambahan dari vendor terkait buffer pengiriman atau kapasitas. |

## Methods

| Method | Description |
| :--- | :--- |
| [clean](methods/clean.md) | Memvalidasi kesesuaian proyek pada `bidding_round` dan memastikan pasangan komponen-vendor terdaftar di `VendorCandidateMatrix`. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |
