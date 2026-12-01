# induk_dari_jatah

Role induk yang disebut kunci `parent` sebuah jatah, atau None.

## Definition

- **Type:** Method
- **Namespace:** `custom_auth.models`
- **Class:** `Role`

```python
def induk_dari_jatah(jatah, building=())
```

## Remarks

Diacu lewat `code`, bukan `name`, karena `name` boleh diganti di panel.
Induk yang barisnya belum ada dibuat dari jatahnya sendiri, supaya
role varian tidak bergantung pada urutan penyemaian.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `jatah` | - | - |
| `building` | - | `()` |
