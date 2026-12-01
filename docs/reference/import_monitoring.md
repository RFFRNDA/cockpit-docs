# import_monitoring

## `import_monitoring.models`

### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `CustomsDeclaration` | Customs Clearance Model (Module 6). |
| `Document` | Document Control Model (Module 5). |
| `NotificationAlert` | Notification event logs (Module 8). |
| `PurchaseOrder` | Purchase Order Monitoring Model (Module 2). |
| `PurchaseOrderSchedule` | Tracks planned vs actual dates for each workflow stage of a Purchase Order. |
| `Supplier` | Supplier Master Registry (Module 1). |
| `SupplierProgress` | Supplier Fabrication Progress (Module 3). |
| `WarehouseReceivingLog` | Warehouse Receiving & Yard QC Model (Module 7). |

| Attribute | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `LAST_STAGE` | - | - |
| `STAGES` | - | - |

### `class import_monitoring.models.CustomsDeclaration`

```python
class CustomsDeclaration
```

**Bases:** `models.Model`

Customs Clearance Model (Module 6).

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `duty` | - | - |
| `filing_id` | - | - |
| `is_paid` | - | - |
| `po` | - | - |
| `sppb` | - | - |
| `status` | - | - |
| `vat` | - | - |

### `class import_monitoring.models.Document`

```python
class Document
```

**Bases:** `models.Model`

Document Control Model (Module 5).

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `STATUS_CHOICES` | - | - |
| `file` | - | - |
| `id` | - | - |
| `po` | - | - |
| `status` | - | - |
| `type` | - | - |

### `class import_monitoring.models.NotificationAlert`

```python
class NotificationAlert
```

**Bases:** `models.Model`

Notification event logs (Module 8).

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `app` | - | - |
| `channel` | - | - |
| `remarks` | - | - |
| `status` | - | - |
| `time` | - | - |

### `class import_monitoring.models.PurchaseOrder`

```python
class PurchaseOrder
```

**Bases:** `models.Model`

Purchase Order Monitoring Model (Module 2).

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `INCOTERM_CHOICES` | - | - |
| `PRIORITY_CHOICES` | - | - |
| `incoterm` | - | - |
| `material` | - | - |
| `po` | - | - |
| `priority` | - | - |
| `qty` | - | - |
| `stage` | - | Name of the stage the PO is at. |
| `stage_index` | - | - |
| `supplier` | - | - |
| `vessel` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `calculate_status` | The logistics status, read from the schedules each time (planned vs actual dates); it is not stored. |

##### `calculate_status`

```python
def calculate_status()
```

The logistics status, read from the schedules each time (planned vs actual dates); it is not stored.
If any stage has actual_date > planned_date, or is overdue (planned_date < today without actual_date), it is 'Delayed'.
If any pending stage has planned_date == today, it is 'Potentially Delayed'.
Otherwise, it is 'On Time'.

### `class import_monitoring.models.PurchaseOrderSchedule`

```python
class PurchaseOrderSchedule
```

**Bases:** `models.Model`

Tracks planned vs actual dates for each workflow stage of a Purchase Order.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `actual_date` | - | - |
| `planned_date` | - | - |
| `po` | - | - |
| `remark` | - | - |
| `stage_index` | - | - |
| `stage_name` | - | Name of the stage this schedule is for, read from `stage_index` like `PurchaseOrder.stage`. |

### `class import_monitoring.models.Supplier`

```python
class Supplier
```

**Bases:** `models.Model`

Supplier Master Registry (Module 1).

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `code` | - | - |
| `country` | - | - |
| `currency` | - | - |
| `email` | - | - |
| `forwarder` | - | - |
| `inspection_type` | - | - |
| `leadtime_port_to_port` | - | - |
| `name` | - | - |
| `port_name` | - | - |
| `remark` | - | - |
| `standard_incoterm` | - | - |

### `class import_monitoring.models.SupplierProgress`

```python
class SupplierProgress
```

**Bases:** `models.Model`

Supplier Fabrication Progress (Module 3).

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `confirmation` | - | - |
| `created_at` | - | - |
| `delay_reason` | - | - |
| `factory_visit` | - | - |
| `inspection_result` | - | - |
| `inspection_schedule` | - | - |
| `material_status` | - | - |
| `media_file` | - | - |
| `milestone` | - | - |
| `notes` | - | - |
| `po` | - | - |
| `progress_percent` | - | - |
| `remark` | - | - |

### `class import_monitoring.models.WarehouseReceivingLog`

```python
class WarehouseReceivingLog
```

**Bases:** `models.Model`

Warehouse Receiving & Yard QC Model (Module 7).

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `bin` | - | - |
| `gate_id` | - | - |
| `inspector` | - | - |
| `po` | - | - |
| `qc_status` | - | - |

## `import_monitoring.views`

### Ringkasan Modul

| Function | Ringkasan |
| :--- | :--- |
| `alerts_queue` | - |
| `api_add_po` | - |
| `api_add_po_schedule` | - |
| `api_add_supplier` | - |
| `api_add_supplier_progress` | - |
| `api_advance_po` | - |
| `api_approve_doc` | - |
| `api_clear_alerts` | - |
| `api_delete_po_schedule` | - |
| `api_delete_supplier_progress` | - |
| `api_get_initial_data` | Returns all data stores formatted as JSON. |
| `api_log_warehouse` | - |
| `api_pay_pib` | Settle the tax of one PIB filing of a PO: the one named by `filingId`, else the PO's latest unpaid one. |
| `api_reject_doc` | - |
| `api_reject_po` | - |
| `api_release_sppb` | - |
| `api_reset_po` | - |
| `api_schedule_inspection` | - |
| `api_update_po_schedule` | - |
| `api_update_supplier_progress` | - |
| `api_upload_doc` | - |
| `customs_declaration` | The declaration a customs request acts on, or None. |
| `customs_portal` | - |
| `customs_tax_rates` | Tarif pajak impor beserta bentuk persennya untuk label di halaman. |
| `dashboard` | - |
| `document_control` | - |
| `import_master` | - |
| `po_monitor` | - |
| `supplier_progress` | - |
| `warehouse_yard` | - |
| `workflow` | - |
| `workflow_stage` | The stage index `text` names, or None when it is no stage of the workflow. |

| Attribute | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `logger` | - | - |

### `import_monitoring.views.alerts_queue`

```python
def import_monitoring.views.alerts_queue(request)
```

### `import_monitoring.views.api_add_po`

```python
def import_monitoring.views.api_add_po(request)
```

### `import_monitoring.views.api_add_po_schedule`

```python
def import_monitoring.views.api_add_po_schedule(request)
```

### `import_monitoring.views.api_add_supplier`

```python
def import_monitoring.views.api_add_supplier(request)
```

### `import_monitoring.views.api_add_supplier_progress`

```python
def import_monitoring.views.api_add_supplier_progress(request)
```

### `import_monitoring.views.api_advance_po`

```python
def import_monitoring.views.api_advance_po(request, po_code)
```

### `import_monitoring.views.api_approve_doc`

```python
def import_monitoring.views.api_approve_doc(request, doc_id)
```

### `import_monitoring.views.api_clear_alerts`

```python
def import_monitoring.views.api_clear_alerts(request)
```

### `import_monitoring.views.api_delete_po_schedule`

```python
def import_monitoring.views.api_delete_po_schedule(request, schedule_id)
```

### `import_monitoring.views.api_delete_supplier_progress`

```python
def import_monitoring.views.api_delete_supplier_progress(request, progress_id)
```

### `import_monitoring.views.api_get_initial_data`

```python
def import_monitoring.views.api_get_initial_data(request)
```

Returns all data stores formatted as JSON.

### `import_monitoring.views.api_log_warehouse`

```python
def import_monitoring.views.api_log_warehouse(request)
```

### `import_monitoring.views.api_pay_pib`

```python
def import_monitoring.views.api_pay_pib(request)
```

Settle the tax of one PIB filing of a PO: the one named by `filingId`, else the PO's latest unpaid one.

A payment never creates a filing. A filing is a fact of its own (its id,
duty and VAT come from the customs office), so it is entered where it is
named: the customs page has no such form, and filings are added in the
Django admin. A PO with no unpaid filing answers 400, so a second click on
a paid PO changes nothing.

### `import_monitoring.views.api_reject_doc`

```python
def import_monitoring.views.api_reject_doc(request, doc_id)
```

### `import_monitoring.views.api_reject_po`

```python
def import_monitoring.views.api_reject_po(request, po_code)
```

### `import_monitoring.views.api_release_sppb`

```python
def import_monitoring.views.api_release_sppb(request)
```

### `import_monitoring.views.api_reset_po`

```python
def import_monitoring.views.api_reset_po(request, po_code)
```

### `import_monitoring.views.api_schedule_inspection`

```python
def import_monitoring.views.api_schedule_inspection(request, po_code)
```

### `import_monitoring.views.api_update_po_schedule`

```python
def import_monitoring.views.api_update_po_schedule(request, schedule_id)
```

### `import_monitoring.views.api_update_supplier_progress`

```python
def import_monitoring.views.api_update_supplier_progress(request, progress_id)
```

### `import_monitoring.views.api_upload_doc`

```python
def import_monitoring.views.api_upload_doc(request)
```

### `import_monitoring.views.customs_declaration`

```python
def import_monitoring.views.customs_declaration(po_obj, data, open_rows)
```

The declaration a customs request acts on, or None.

A PO shipped in parts has a PIB filing per part, so a request that names one
(`filingId`) gets exactly that one. The customs page only picks a PO; for it
the latest declaration (highest id) among `open_rows` is the one meant: not
yet paid for a payment, not yet cleared for a release.

### `import_monitoring.views.customs_portal`

```python
def import_monitoring.views.customs_portal(request)
```

### `import_monitoring.views.customs_tax_rates`

```python
def import_monitoring.views.customs_tax_rates()
```

Tarif pajak impor beserta bentuk persennya untuk label di halaman.

Halaman customs menghitung estimasi pajak di browser supaya angkanya
berubah seketika saat nilai declared diketik. Supaya perhitungan itu tidak
jadi salinan kedua dari yang dipakai `api_pay_pib`, tarifnya dikirim dari
sini, bukan ditulis lagi di JS-nya.

### `import_monitoring.views.dashboard`

```python
def import_monitoring.views.dashboard(request)
```

### `import_monitoring.views.document_control`

```python
def import_monitoring.views.document_control(request)
```

### `import_monitoring.views.import_master`

```python
def import_monitoring.views.import_master(request)
```

### `import_monitoring.views.po_monitor`

```python
def import_monitoring.views.po_monitor(request)
```

### `import_monitoring.views.supplier_progress`

```python
def import_monitoring.views.supplier_progress(request)
```

### `import_monitoring.views.warehouse_yard`

```python
def import_monitoring.views.warehouse_yard(request)
```

### `import_monitoring.views.workflow`

```python
def import_monitoring.views.workflow(request)
```

### `import_monitoring.views.workflow_stage`

```python
def import_monitoring.views.workflow_stage(text)
```

The stage index `text` names, or None when it is no stage of the workflow.
