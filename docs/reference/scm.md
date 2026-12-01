# scm

## `scm.models`

### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `ClassSociety` | A marine classification society, held by vendors and required by components. |
| `ComponentType` | The part of the ship a work group buys for, finer than the SWBS group IM4 records: IM4 keeps no component |
| `LeadClass` | How long a kind of material takes from PO to arrival at PAL. |
| `LeadTime` | Median days from PO to arrival at PAL for one class, over every work group the ERP saw arrive. |
| `LeadTimeArrival` | One work group the ERP saw arrive: a row its class's `LeadTime` is taken over, with who sold it and from where. |
| `MaterialCatalog` | Master Engineering Registry for standard shipbuilding components. |
| `MaterialClassRequirement` | One class society a component must be certified by; any one of a component's rows suffices. |
| `PriceDeal` | Finalized price and terms agreed between the Yard and the Vendor. |
| `PriceNegotiation` | Price negotiation phase for a specific vendor's bid response. |
| `ProcurementBiddingRound` | Defines an active sourcing window where project material lists are |
| `PurchaseOrderIssue` | Issuance of formal Purchase Order based on the approved price deal. |
| `SCMProjectRequirement` | NEW LINKAGE MODEL: Connects structural components to be prepared for the project |
| `Vendor` | Supplier Registry managed by the Procurement Department. |
| `VendorBidResponse` | Captures the quotation details submitted by a vendor for a specific |
| `VendorCandidateMatrix` | The Sourcing Engine. Maps one catalog item to multiple prospective vendors |
| `VendorCertification` | One class society certificate a vendor holds. |
| `VendorPriceHistory` | Log of unit price changes over time for a specific component-vendor mapping. |
| `WorkGroup` | One work group of a project's Material Progress, on the WBS node it sits on. |
| `WorkGroupClass` | The lead-time class and component type of every work group bearing this name, in any project. |

| Attribute | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `CLASS_SOCIETIES` | - | - |
| `CURRENCIES` | - | - |

### `class scm.models.ClassSociety`

```python
class ClassSociety
```

**Bases:** `models.Model`

A marine classification society, held by vendors and required by components.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `code` | - | - |

### `class scm.models.ComponentType`

```python
class ComponentType
```

**Bases:** `models.TextChoices`

The part of the ship a work group buys for, finer than the SWBS group IM4 records: IM4 keeps no component
type for a work group anywhere (checked across its tables 3 Nov 2026), so it is read off the work group's name.

Main engine and transmission are apart because their lead times are what SCM plans a ship around.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `AUXILIARY` | - | - |
| `DECK` | - | - |
| `ELECTRICAL` | - | - |
| `HULL` | - | - |
| `MAIN_ENGINE` | - | - |
| `NAVIGATION` | - | - |
| `OTHER` | - | - |
| `OUTFITTING` | - | - |
| `PIPING` | - | - |
| `PROPULSION` | - | - |
| `WEAPONS` | - | - |

### `class scm.models.LeadClass`

```python
class LeadClass
```

**Bases:** `models.TextChoices`

How long a kind of material takes from PO to arrival at PAL.

Three, because the ERP's own plans for the yards' running ships (Material
Progress, `plan_used_date - plan_po`) cluster that way: bulk and outfitting
up to 351 days, equipment up to 591, propulsion and weapons beyond.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `BULK` | - | - |
| `EQUIPMENT` | - | - |
| `MAJOR` | - | - |

### `class scm.models.LeadTime`

```python
class LeadTime
```

**Bases:** `models.Model`

Median days from PO to arrival at PAL for one class, over every work group the ERP saw arrive.

A snapshot of the ERP, rewritten on every ETL run like the monthly figures:
it moves as more material arrives.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `lead_class` | - | - |
| `max_days` | - | - |
| `median_days` | - | - |
| `min_days` | - | - |
| `objects` | - | - |
| `population` | - | - |
| `sample_size` | - | - |
| `synced_at` | - | - |

### `class scm.models.LeadTimeArrival`

```python
class LeadTimeArrival
```

**Bases:** `models.Model`

One work group the ERP saw arrive: a row its class's `LeadTime` is taken over, with who sold it and from where.

Rewritten with `LeadTime` on every ETL run, so a page's material detail always adds up to the class figure.
Vendor, country and incoterm come from the PO the work group names; they stay empty when that PO is not found.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `country` | - | - |
| `days` | - | - |
| `erp_id` | - | - |
| `incoterm` | - | - |
| `lead_class` | - | - |
| `name` | - | - |
| `objects` | - | - |
| `project_code` | - | - |
| `swbs_group` | - | - |
| `vendor` | - | - |

### `class scm.models.MaterialCatalog`

```python
class MaterialCatalog
```

**Bases:** `models.Model`

Master Engineering Registry for standard shipbuilding components.
Maintained by the SCM app, referenced across all shipyard projects.

``specification`` is free text for people to read. The class societies a
component requires are rows of ``MaterialClassRequirement``: matching the
society codes inside the text read "COLREGs" as a Lloyd's Register rule.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `CATEGORY_CHOICES` | - | - |
| `category` | - | - |
| `name` | - | - |
| `part_no` | - | - |
| `required_societies` | - | - |
| `specification` | - | - |
| `unit_of_measure` | - | - |

### `class scm.models.MaterialClassRequirement`

```python
class MaterialClassRequirement
```

**Bases:** `models.Model`

One class society a component must be certified by; any one of a component's rows suffices.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `component` | - | - |
| `society` | - | - |

### `class scm.models.PriceDeal`

```python
class PriceDeal
```

**Bases:** `models.Model`

Finalized price and terms agreed between the Yard and the Vendor.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `approved_at` | - | - |
| `approved_by_yard` | - | - |
| `deal_date` | - | - |
| `final_currency` | - | - |
| `final_unit_price` | - | - |
| `negotiation` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `save` | - |

##### `save`

```python
def save(*args, **kwargs)
```

### `class scm.models.PriceNegotiation`

```python
class PriceNegotiation
```

**Bases:** `models.Model`

Price negotiation phase for a specific vendor's bid response.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `bid_response` | - | - |
| `counter_unit_price` | - | - |
| `created_at` | - | - |
| `negotiation_log` | - | - |
| `status` | - | - |
| `target_unit_price` | - | - |
| `updated_at` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `save` | - |

##### `save`

```python
def save(*args, **kwargs)
```

### `class scm.models.ProcurementBiddingRound`

```python
class ProcurementBiddingRound
```

**Bases:** `models.Model`

Defines an active sourcing window where project material lists are 
opened up for vendor visibility and quotation submissions.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `bid_deadline` | - | - |
| `created_at` | - | - |
| `is_published` | - | - |
| `project` | - | - |
| `title` | - | - |

### `class scm.models.PurchaseOrderIssue`

```python
class PurchaseOrderIssue
```

**Bases:** `models.Model`

Issuance of formal Purchase Order based on the approved price deal.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `created_at` | - | - |
| `issued_date` | - | - |
| `po_document_ref` | - | - |
| `po_number` | - | - |
| `price_deal` | - | - |
| `status` | - | - |
| `terms_and_conditions` | - | - |
| `updated_at` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `save` | - |

##### `save`

```python
def save(*args, **kwargs)
```

### `class scm.models.SCMProjectRequirement`

```python
class SCMProjectRequirement
```

**Bases:** `models.Model`

NEW LINKAGE MODEL: Connects structural components to be prepared for the project
by dynamically bridging pinishi.Project, pinishi.TaskRegister, and scm.MaterialCatalog.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `STATUS_CHOICES` | - | - |
| `component` | - | - |
| `dynamic_order_deadline` | - | Calculates the exact date a PO must be placed based on the selected vendor's |
| `lead_time_drift_warning` | - | True if the current date is past or equal to the dynamic_order_deadline. |
| `project` | - | - |
| `purchasing_plan_track` | - | - |
| `quantity_required` | - | - |
| `selected_vendor_route` | - | - |
| `status` | - | - |
| `target_arrival_date` | - | - |
| `wbs_task` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `clean` | The task, plan and route must belong to this requirement's project and component. |
| `save` | - |
| `selected_bids` | Bids from the vendor of the selected route, the one record of which vendor was chosen. |

##### `clean`

```python
def clean()
```

The task, plan and route must belong to this requirement's project and component.

Rules across one row's own foreign keys, so they live here rather than
in a database constraint that cannot reach the other tables.

##### `save`

```python
def save(*args, **kwargs)
```

##### `selected_bids`

```python
def selected_bids()
```

Bids from the vendor of the selected route, the one record of which vendor was chosen.

### `class scm.models.Vendor`

```python
class Vendor
```

**Bases:** `models.Model`

Supplier Registry managed by the Procurement Department.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `certifications` | - | - |
| `code` | - | - |
| `contact_email` | - | - |
| `is_active` | - | - |
| `name` | - | - |
| `phone` | - | - |

### `class scm.models.VendorBidResponse`

```python
class VendorBidResponse
```

**Bases:** `models.Model`

Captures the quotation details submitted by a vendor for a specific 
project requirement, based on the Vendor Candidate Matrix.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `bidding_round` | - | - |
| `is_selected_by_yard` | - | Whether the requirement's selected route is this bid's vendor. |
| `offered_currency` | - | - |
| `offered_lead_time_days` | - | - |
| `offered_unit_price` | - | - |
| `requirement` | - | - |
| `submitted_at` | - | - |
| `vendor` | - | - |
| `vendor_remarks` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `clean` | - |

##### `clean`

```python
def clean()
```

### `class scm.models.VendorCandidateMatrix`

```python
class VendorCandidateMatrix
```

**Bases:** `models.Model`

The Sourcing Engine. Maps one catalog item to multiple prospective vendors 
with distinct variables (lead time, cost, MOQ).

The price lives in ``VendorPriceHistory`` only; ``current_price()`` reads the
row in force. A copy here was rewritten on save and never followed an edit
made to the history.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `component` | - | - |
| `lead_time_days` | - | - |
| `moq` | - | - |
| `notes` | - | - |
| `vendor` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `currency_in_force` | The currency of the price in force on ``on_date`` as a query expression, for a filter of a list of routes. |
| `current_price` | The history row in force on ``on_date`` (today by default), or None. |
| `set_price` | Record a price from ``effective_date`` on, unless the row there already says so. |

##### `currency_in_force`

```python
def currency_in_force(on_date)
```

The currency of the price in force on ``on_date`` as a query expression, for a filter of a list of routes.

The rule of :meth:`current_price`, which needs the history of each route loaded: of the rows effective on or
before the day, the first in `VendorPriceHistory.Meta.ordering`. The admin writes the same rule for the price
(`scm/admin.py`, `price_in_force`, marked there with the one home it is to have).

##### `current_price`

```python
def current_price(on_date=None)
```

The history row in force on ``on_date`` (today by default), or None.

The latest effective date not after that day; on one date the row
written last. Reads ``price_history`` through the related manager, so a
caller listing many matrices prefetches it.

##### `set_price`

```python
def set_price(unit_price, currency, effective_date)
```

Record a price from ``effective_date`` on, unless the row there already says so.

Appends rather than overwrites: a second price for the same date keeps
the first one in the history.

### `class scm.models.VendorCertification`

```python
class VendorCertification
```

**Bases:** `models.Model`

One class society certificate a vendor holds.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `society` | - | - |
| `vendor` | - | - |

### `class scm.models.VendorPriceHistory`

```python
class VendorPriceHistory
```

**Bases:** `models.Model`

Log of unit price changes over time for a specific component-vendor mapping.

Append-only and the only place a matrix price is kept. Several rows may
share a date; the one written last is the price of that date.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `created_at` | - | - |
| `currency` | - | - |
| `effective_date` | - | - |
| `matrix` | - | - |
| `unit_price` | - | - |

### `class scm.models.WorkGroup`

```python
class WorkGroup
```

**Bases:** `models.Model`

One work group of a project's Material Progress, on the WBS node it sits on.

Kept only for its name and node: an IPP line's materials take the lead time of
the work groups on the IPP line's own WBS node. Replaced whole per project on
every ETL run, as `MaterialNeed` is.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `erp_id` | - | - |
| `erp_wbs_id` | - | - |
| `name` | - | - |
| `objects` | - | - |
| `project` | - | - |

### `class scm.models.WorkGroupClass`

```python
class WorkGroupClass
```

**Bases:** `models.Model`

The lead-time class and component type of every work group bearing this name, in any project.

Keyed by name, not by work group, so a class outlives the ETL that replaces
the work groups, and a name met again on the next ship is classed already.
`source` covers both answers: SCM confirms a name's class and component together.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `SOURCE_CHOICES` | - | - |
| `SOURCE_LLM` | - | - |
| `SOURCE_SCM` | - | - |
| `component` | - | - |
| `confirmed` | `bool` | - |
| `key` | - | - |
| `lead_class` | - | - |
| `name` | - | - |
| `objects` | - | - |
| `source` | - | - |
| `updated_at` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `confirm` | SCM's answer for this name; a proposal never overwrites it afterwards. |
| `key_of` | Case, spacing and punctuation dropped: the ERP writes "Batch 2" and "Batch-2" for one work group. |

##### `confirm`

```python
def confirm(lead_class: str, component: str) -> None
```

SCM's answer for this name; a proposal never overwrites it afterwards.

##### `key_of`

```python
def key_of(name: str) -> str
```

Case, spacing and punctuation dropped: the ERP writes "Batch 2" and "Batch-2" for one work group.

## `scm.views`

### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `AllocateRequirementView` | - |
| `AssignVendorRouteView` | - |
| `MapLegacyPlanView` | - |
| `MatrixCreateView` | - |
| `MatrixDeleteView` | - |
| `MatrixUpdateView` | - |
| `PriceDealDetailView` | - |
| `PriceNegotiationView` | - |
| `PurchaseOrderIssueDetailView` | - |
| `ScmDashboardView` | - |
| `TriggerAutoPRView` | - |
| `VendorBidsListView` | - |
| `VendorCandidateMatrixListView` | - |
| `VendorPortalView` | - |

| Function | Ringkasan |
| :--- | :--- |
| `filter_vocabulary` | Kosakata yang dipakai dropdown di template. |
| `generate_po_pdf` | - |
| `get_dashboard_data` | - |

| Attribute | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `LEAD_TIME_BANDS` | - | - |
| `MATRIX_PAGE_SIZE` | - | - |
| `logger` | - | - |

### `class scm.views.AllocateRequirementView`

```python
class AllocateRequirementView
```

**Bases:** `View`

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `post` | - |

##### `post`

```python
def post(request, *args, **kwargs)
```

### `class scm.views.AssignVendorRouteView`

```python
class AssignVendorRouteView
```

**Bases:** `View`

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `post` | - |

##### `post`

```python
def post(request, *args, **kwargs)
```

### `class scm.views.MapLegacyPlanView`

```python
class MapLegacyPlanView
```

**Bases:** `View`

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `post` | - |

##### `post`

```python
def post(request, *args, **kwargs)
```

### `class scm.views.MatrixCreateView`

```python
class MatrixCreateView
```

**Bases:** `View`

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `post` | - |

##### `post`

```python
def post(request, *args, **kwargs)
```

### `class scm.views.MatrixDeleteView`

```python
class MatrixDeleteView
```

**Bases:** `View`

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `post` | - |

##### `post`

```python
def post(request, pk, *args, **kwargs)
```

### `class scm.views.MatrixUpdateView`

```python
class MatrixUpdateView
```

**Bases:** `View`

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `post` | - |

##### `post`

```python
def post(request, pk, *args, **kwargs)
```

### `class scm.views.PriceDealDetailView`

```python
class PriceDealDetailView
```

**Bases:** `View`

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `get` | - |
| `post` | - |

##### `get`

```python
def get(request, deal_id)
```

##### `post`

```python
def post(request, deal_id)
```

### `class scm.views.PriceNegotiationView`

```python
class PriceNegotiationView
```

**Bases:** `View`

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `get` | - |
| `post` | - |

##### `get`

```python
def get(request, bid_id)
```

##### `post`

```python
def post(request, bid_id)
```

### `class scm.views.PurchaseOrderIssueDetailView`

```python
class PurchaseOrderIssueDetailView
```

**Bases:** `View`

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `get` | - |
| `post` | - |

##### `get`

```python
def get(request, po_id)
```

##### `post`

```python
def post(request, po_id)
```

### `class scm.views.ScmDashboardView`

```python
class ScmDashboardView
```

**Bases:** `TemplateView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `template_name` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `get_context_data` | - |

##### `get_context_data`

```python
def get_context_data(**kwargs)
```

### `class scm.views.TriggerAutoPRView`

```python
class TriggerAutoPRView
```

**Bases:** `View`

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `post` | - |

##### `post`

```python
def post(request, *args, **kwargs)
```

### `class scm.views.VendorBidsListView`

```python
class VendorBidsListView
```

**Bases:** `TemplateView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `template_name` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `get_context_data` | - |

##### `get_context_data`

```python
def get_context_data(**kwargs)
```

### `class scm.views.VendorCandidateMatrixListView`

```python
class VendorCandidateMatrixListView
```

**Bases:** `TemplateView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `template_name` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `get_context_data` | - |

##### `get_context_data`

```python
def get_context_data(**kwargs)
```

### `class scm.views.VendorPortalView`

```python
class VendorPortalView
```

**Bases:** `TemplateView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `template_name` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `get_context_data` | - |
| `post` | - |

##### `get_context_data`

```python
def get_context_data(**kwargs)
```

##### `post`

```python
def post(request, *args, **kwargs)
```

### `scm.views.filter_vocabulary`

```python
def scm.views.filter_vocabulary(*, with_currency_filter=False)
```

Kosakata yang dipakai dropdown di template.

Semuanya dibaca dari satu tempat di Python supaya tidak bisa berbeda dari
yang dipakai model dan validator. ``currency_filter_options`` sengaja tidak
memakai ``CURRENCIES``: yang menyaring harus memuat setiap mata uang yang
benar-benar ada di tabel, termasuk yang masuk lewat import di luar daftar.

### `scm.views.generate_po_pdf`

```python
def scm.views.generate_po_pdf(po)
```

### `scm.views.get_dashboard_data`

```python
def scm.views.get_dashboard_data()
```
