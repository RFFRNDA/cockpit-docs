# VendorFilter

The vendor a link from the vendor's page asks for: a chip beside the table, not a control of the panel.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.views`
- **Bases:** `Filter`

```python
class VendorFilter(param, *, label='', lookup=(), default=None, help_text='', in_panel=True)
```

## Remarks

DEBT: the list has no control that picks one vendor; this filter is reached from the vendor's own page, and the Ledger search
finds a piece of a name among payees and projects too. `Choice(related_model=)` becomes a text box beyond `CHOICE_MAX` vendors
and its value is text where `vendor` holds an id, but the searchable combobox (`js/shared/combobox.js`, remote mode) can be the
control: a `<select name="vendor">` in the filter form sends the id, and `data-combobox-src` reads `{results: [{id, label}], truncated}`
from any endpoint. Missing are that endpoint, which no route of `account_payable/urls.py` is for vendors, and a filter kind in`ship_monitor/tables` that draws the combobox from a `Filter`. A `vendor_search` view with its route and that filter kind remove it.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [kind](attributes/kind.md) | Penanda jenis kontrol filter (`'vendor'`) untuk menandai chip filter vendor di luar panel kontrol standar. |

## Methods

| Method | Description |
| :--- | :--- |
| [apply](methods/apply.md) | Menyaring queryset `APEntry` ke satu `vendor_id` UUID yang valid, atau mengembalikan queryset kosong jika ID tidak valid. |
| [context](methods/context.md) | Menyertakan nama vendor terpilih dan pesan kosong ke konteks tampilan chip filter vendor. |
| [read](methods/read.md) | Membaca nilai string ID vendor dari parameter query request dengan memangkas spasi ujungnya. |
