# payee_name

Who ERP paid: the vendor's name, else the name of the partner of the first payment that has one, else ''.

## Definition

- **Type:** Attribute
- **Namespace:** `account_payable.models`
- **Class:** `APEntry`

## Remarks

A person, a bank or an agency has no vendor, so the partner is the only name its payee has. Read from the
payments the page loaded (`payment_preview`, whose partners `with_payment_preview` joins) and from no
others, so a page that did not load them shows no name instead of asking for one per row.

DEBT: the list, the AP window and the proposal pages are tested to name the payee; the analytics entry page and
the approval matrix PDF read this too and are not. A test per page removes it.
