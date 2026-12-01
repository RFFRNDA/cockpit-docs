# scm.models

Model domain SCM yang mencakup katalog material, daftar vendor, matriks kandidat, tender/bidding, negosiasi harga, penerbitan PO, serta klasifikasi dan lead time work group dari ERP.

## Definition

- **Type:** Module
- **Module:** SCM
- **Namespace:** `scm.models`

## Classes

| Class | Description |
| :--- | :--- |
| [ClassSociety](classes/ClassSociety/index.md) | A marine classification society, held by vendors and required by components. |
| [ComponentType](classes/ComponentType/index.md) | The part of the ship a work group buys for, finer than the SWBS group IM4 records: IM4 keeps no component type for a work group anywhere (checked across its tables 3 Nov 2026), so it is read off the work group's name. |
| [LeadClass](classes/LeadClass/index.md) | How long a kind of material takes from PO to arrival at PAL. |
| [LeadTime](classes/LeadTime/index.md) | Median days from PO to arrival at PAL for one class, over every work group the ERP saw arrive. |
| [LeadTimeArrival](classes/LeadTimeArrival/index.md) | One work group the ERP saw arrive: a row its class's `LeadTime` is taken over, with who sold it and from where. |
| [MaterialCatalog](classes/MaterialCatalog/index.md) | Master Engineering Registry for standard shipbuilding components. Maintained by the SCM app, referenced across all shipyard projects. |
| [MaterialClassRequirement](classes/MaterialClassRequirement/index.md) | One class society a component must be certified by; any one of a component's rows suffices. |
| [PriceDeal](classes/PriceDeal/index.md) | Finalized price and terms agreed between the Yard and the Vendor. |
| [PriceNegotiation](classes/PriceNegotiation/index.md) | Price negotiation phase for a specific vendor's bid response. |
| [ProcurementBiddingRound](classes/ProcurementBiddingRound/index.md) | Defines an active sourcing window where project material lists are opened up for vendor visibility and quotation submissions. |
| [PurchaseOrderIssue](classes/PurchaseOrderIssue/index.md) | Issuance of formal Purchase Order based on the approved price deal. |
| [SCMProjectRequirement](classes/SCMProjectRequirement/index.md) | NEW LINKAGE MODEL: Connects structural components to be prepared for the project by dynamically bridging pinishi.Project, pinishi.TaskRegister, and scm.MaterialCatalog. |
| [Vendor](classes/Vendor/index.md) | Supplier Registry managed by the Procurement Department. |
| [VendorBidResponse](classes/VendorBidResponse/index.md) | Captures the quotation details submitted by a vendor for a specific project requirement, based on the Vendor Candidate Matrix. |
| [VendorCandidateMatrix](classes/VendorCandidateMatrix/index.md) | The Sourcing Engine. Maps one catalog item to multiple prospective vendors with distinct variables (lead time, cost, MOQ). |
| [VendorCertification](classes/VendorCertification/index.md) | One class society certificate a vendor holds. |
| [VendorPriceHistory](classes/VendorPriceHistory/index.md) | Log of unit price changes over time for a specific component-vendor mapping. |
| [WorkGroup](classes/WorkGroup/index.md) | One work group of a project's Material Progress, on the WBS node it sits on. |
| [WorkGroupClass](classes/WorkGroupClass/index.md) | The lead-time class and component type of every work group bearing this name, in any project. |

## Attributes

| Attribute | Description |
| :--- | :--- |
| [CLASS_SOCIETIES](attributes/CLASS_SOCIETIES.md) | Daftar kode badan klasifikasi maritim standar yang diinstal ke tabel `ClassSociety`. |
| [CURRENCIES](attributes/CURRENCIES.md) | Daftar pilihan pasangan kode dan label mata uang yang ditawarkan saat membuat entri baru di SCM. |
