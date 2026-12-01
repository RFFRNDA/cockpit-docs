# add_material_document

Unggah dokumen ke satu batch material, dari drawer di tab Materials.

## Definition

- **Type:** Function
- **Namespace:** `pinishi.views`

```python
def add_material_document(request, plan_id)
```

## Remarks

Pola request.FILES mentah, bukan ModelForm, mengikuti `project_mom()` di
atas: validatornya tidak jalan lewat `full_clean()` pada `.create()`, jadi
dipanggil sendiri lewat `rejected()`. Tahapnya opsional; seperti "Stage
sekarang" di form batch, nilai `BusinessProcess` mana pun diterima (lihat`PROCUREMENT_ORIGIN_STAGES`), dan form-nya hanya menawarkan jalur batch ini.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |
| `plan_id` | - | - |
