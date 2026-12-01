# VendorCertification

One class society certificate a vendor holds.

## Definition

- **Type:** Class
- **Namespace:** `scm.models`
- **Bases:** `models.Model`

```python
class VendorCertification
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [society](attributes/society.md) | Relasi ForeignKey ke `ClassSociety` yang dimiliki sertifikatnya oleh vendor. |
| [vendor](attributes/vendor.md) | Relasi ForeignKey ke `Vendor` pemegang sertifikat klasifikasi. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |
