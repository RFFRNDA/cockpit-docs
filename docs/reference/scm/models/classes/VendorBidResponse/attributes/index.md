# Attributes (VendorBidResponse)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [bidding_round](bidding_round.md) | - | Relasi ForeignKey ke `ProcurementBiddingRound` tempat penawaran diajukan. |
| [is_selected_by_yard](is_selected_by_yard.md) | - | Whether the requirement's selected route is this bid's vendor. |
| [offered_currency](offered_currency.md) | - | Kode mata uang tiga huruf dari harga penawaran vendor. |
| [offered_lead_time_days](offered_lead_time_days.md) | - | Estimasi lead time pengiriman ke galangan dalam hari yang dijamin vendor. |
| [offered_unit_price](offered_unit_price.md) | - | Harga satuan yang ditawarkan oleh vendor pada penawaran ini. |
| [requirement](requirement.md) | - | Relasi ForeignKey ke `SCMProjectRequirement` yang ditawar oleh vendor. |
| [submitted_at](submitted_at.md) | - | Timestamp waktu pengajuan atau pembaruan terakhir penawaran vendor. |
| [vendor](vendor.md) | - | Relasi ForeignKey ke `Vendor` yang mengirimkan penawaran. |
| [vendor_remarks](vendor_remarks.md) | - | Catatan tambahan dari vendor terkait buffer pengiriman atau kapasitas. |
