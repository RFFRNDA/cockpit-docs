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
| [kind](attributes/kind.md) | - |

## Methods

| Method | Description |
| :--- | :--- |
| [apply](methods/apply.md) | - |
| [context](methods/context.md) | - |
| [read](methods/read.md) | - |
