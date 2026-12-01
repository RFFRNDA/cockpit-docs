# Functions (account_payable.services.erp_partner)

| Function | Description |
| :--- | :--- |
| [clean_partner_name](clean_partner_name.md) | The partner name as `ErpPartner` keeps it: trimmed and cut to the column, so one odd value stops no sync. |
| [reconcile](reconcile.md) | Bring ``partner`` to the name and tax number ERP gives now, without saving; the fields that changed. |
| [remember](remember.md) | The `ErpPartner` of ERP partner ``source_id``, made when new, and renamed or given the tax number ERP has now. |
