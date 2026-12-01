# scm.views

View dan endpoint JSON untuk dashboard SCM, alokasi kebutuhan proyek, pengelolaan VendorCandidateMatrix, portal vendor, negosiasi harga, persetujuan deal, dan penerbitan PO beserta PDF.

## Definition

- **Type:** Module
- **Module:** SCM
- **Namespace:** `scm.views`

## Classes

| Class | Description |
| :--- | :--- |
| [AllocateRequirementView](classes/AllocateRequirementView/index.md) | View endpoint untuk mengalokasikan kebutuhan material baru proyek ke `SCMProjectRequirement`. |
| [AssignVendorRouteView](classes/AssignVendorRouteView/index.md) | View endpoint untuk menetapkan rute vendor terpilih pada sebuah `SCMProjectRequirement`. |
| [MapLegacyPlanView](classes/MapLegacyPlanView/index.md) | View endpoint untuk memetakan baris `PurchasingPlan` lama menjadi `SCMProjectRequirement`. |
| [MatrixCreateView](classes/MatrixCreateView/index.md) | View endpoint untuk menambahkan entri rute baru pada `VendorCandidateMatrix`. |
| [MatrixDeleteView](classes/MatrixDeleteView/index.md) | View endpoint untuk menghapus satu entri `VendorCandidateMatrix`. |
| [MatrixUpdateView](classes/MatrixUpdateView/index.md) | View endpoint untuk memperbarui atribut dan harga efektif pada `VendorCandidateMatrix`. |
| [PriceDealDetailView](classes/PriceDealDetailView/index.md) | View untuk meninjau dan menyetujui rincian `PriceDeal` hasil negosiasi. |
| [PriceNegotiationView](classes/PriceNegotiationView/index.md) | View untuk mengelola proses negosiasi harga atas sebuah `VendorBidResponse`. |
| [PurchaseOrderIssueDetailView](classes/PurchaseOrderIssueDetailView/index.md) | View untuk melengkapi dan menerbitkan dokumen `PurchaseOrderIssue`. |
| [ScmDashboardView](classes/ScmDashboardView/index.md) | TemplateView halaman utama dashboard SCM. |
| [TriggerAutoPRView](classes/TriggerAutoPRView/index.md) | View endpoint untuk memicu perubahan status kebutuhan proyek menjadi PR terbuat. |
| [VendorBidsListView](classes/VendorBidsListView/index.md) | TemplateView untuk menampilkan daftar penawaran vendor beserta status negosiasi, deal, dan PO. |
| [VendorCandidateMatrixListView](classes/VendorCandidateMatrixListView/index.md) | TemplateView untuk menampilkan dan menyaring daftar `VendorCandidateMatrix` secara terpaginasi di server. |
| [VendorPortalView](classes/VendorPortalView/index.md) | TemplateView sekaligus endpoint pengajuan dan penarikan penawaran untuk portal vendor. |

## Functions

| Function | Description |
| :--- | :--- |
| [filter_vocabulary](functions/filter_vocabulary.md) | Kosakata yang dipakai dropdown di template. |
| [generate_po_pdf](functions/generate_po_pdf.md) | Membuat dokumen PDF Purchase Order di direktori media menggunakan ReportLab lalu menyimpan path-nya ke `po.po_document_ref`. |
| [get_dashboard_data](functions/get_dashboard_data.md) | Mengumpulkan dan memformat data proyek, katalog, vendor, matriks kandidat, serta daftar bid untuk dashboard dan tampilan SCM. |

## Attributes

| Attribute | Description |
| :--- | :--- |
| [LEAD_TIME_BANDS](attributes/LEAD_TIME_BANDS.md) | Pemetaan kategori filter risiko lead time (`'LOW'`, `'MED'`, `'HIGH'`) ke objek `Q` Django. |
| [logger](attributes/logger.md) | Instance logger modul `scm.views`. |
| [MATRIX_PAGE_SIZE](attributes/MATRIX_PAGE_SIZE.md) | Jumlah baris per halaman pada daftar `VendorCandidateMatrixListView`. |
