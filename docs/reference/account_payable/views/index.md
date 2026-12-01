# account_payable.views

## Definition

- **Type:** Module
- **Module:** Account Payable
- **Namespace:** `account_payable.views`

## Classes

| Class | Description |
| :--- | :--- |
| [CurrencyChoice](classes/CurrencyChoice/index.md) | The currency chips: a symbol typed in any case in a saved link is the symbol stored, as the old form's `iexact` read it. |
| [InstrumentChoice](classes/InstrumentChoice/index.md) | The instrument chips, with `none` for the APs that have no instrument, which is not the same as any. |
| [KindChoice](classes/KindChoice/index.md) | The Goods, Services and Other chips: an AP holding both vendor code endings is in Goods and in Services. |
| [LedgerSearch](classes/LedgerSearch/index.md) | The text of the AP list's search box: one phrase, looked for where `_filter_entries` looks for it. |
| [ScfScope](classes/ScfScope/index.md) | Which APs a table lists by whether they are SCF (`services.scf`): the two picks hold every AP between them. |
| [StatusScope](classes/StatusScope/index.md) | Which APs a table lists by how their money went out: Not paid until the reader picks another. |
| [VendorFilter](classes/VendorFilter/index.md) | The vendor a link from the vendor's page asks for: a chip beside the table, not a control of the panel. |
| [VendorRow](classes/VendorRow/index.md) | One row of the vendor list: the vendor, what its invoices stand at and what it is flagged for, and its latest verification. |

## Functions

| Function | Description |
| :--- | :--- |
| [abc_analytics_dashboard](functions/abc_analytics_dashboard.md) | ABC Classification Dashboard |
| [agent_figure](functions/agent_figure.md) | The rows one figure of an AP Agent card was counted from, the columns it reads highlighted. |
| [agent_source](functions/agent_source.md) | A row the AP Agent cites, on the page that shows it now, with the row as the fragment. |
| [allocation_day_label](functions/allocation_day_label.md) | `2026-11-10 · Rp 5.000.000 Kas BNI, USD 1.000`: a day and what stands on it, each row as the card writes it. |
| [analytics_stage](functions/analytics_stage.md) | The APs one payment stage of one period counts, which the stages tile's proof and bar open. |
| [ap_add](functions/ap_add.md) | Treasury adds one non-ERP payable by hand (an LC, SKBDN, ...): one full installment. |
| [ap_add_suggest](functions/ap_add_suggest.md) | Up to `SUGGESTION_LIMIT` vendor names or project codes holding `q`, for the Add AP form's suggestions. |
| [ap_attention](functions/ap_attention.md) | What waits for Treasury to look at (`services.attention`): payments the sync held out of the AP list, payments in an AP that ERP reads as no payable, approvals on hold, the lines of an Obligo list that the payments do not bear out, the documents of a facility usage list that the APs and ERP do not bear out, and vendors whose names read alike (`vendor_group` and `vendor_distinct` answer those). |
| [ap_attention_rows](functions/ap_attention_rows.md) | Only the table of `ap_attention`: the answer to a page number. |
| [ap_batch_rows](functions/ap_batch_rows.md) | One page of the APs selected for a batch, with what each would add: the body of the add-to-batch dialog. |
| [ap_entry_apply_ties](functions/ap_entry_apply_ties.md) | Treasury confirms the ties the AP's page suggested, with one button, and comes back to that page. |
| [ap_entry_delete](functions/ap_entry_delete.md) | The holder of the Delete level of `rbac.LC` deletes a payable that was added here, with its installments. |
| [ap_entry_detail_view](functions/ap_entry_detail_view.md) | One AP: its ERP payments, installments and risk. For payment approval members and analytics readers. |
| [ap_entry_edit](functions/ap_entry_edit.md) | The holder of the Edit level of `rbac.LC` changes a payable that was added here (an LC, SKBDN, ...): the Add AP form, filled in with what it holds. |
| [ap_entry_list](functions/ap_entry_list.md) | AP entries with search, filters and pagination; treasury also builds batches here. |
| [ap_entry_panel](functions/ap_entry_panel.md) | One AP in a modal: its facts and installments. Treasury edits the installments still free to change. |
| [ap_entry_rows](functions/ap_entry_rows.md) | Only the table of `ap_entry_list`: the answer to a page number, so the filter panel above it stays as it is. |
| [ap_entry_selectable](functions/ap_entry_selectable.md) | The ids select all picks: every AP the list's filters keep that can still go into a batch, not only the page on screen. |
| [ap_entry_table_spec](functions/ap_entry_table_spec.md) | The AP list as a table: its head, the filters of its panel and its page foot are all read from here. |
| [ap_erp_payment_rows](functions/ap_erp_payment_rows.md) | Only the table of `ap_erp_payments`: the answer to a page number, so the panel above it stays as it is. |
| [ap_erp_payments](functions/ap_erp_payments.md) | The ERP payments of one AP, filter panel and table, as the answer to the lazy load inside the AP modal or on the AP's detail page, and to its Apply Filter. |
| [ap_erp_payments_page](functions/ap_erp_payments_page.md) | The ERP payments of one AP as a page of its own, for a browser that runs no scripts. |
| [ap_instrument_import](functions/ap_instrument_import.md) | Where the Add AP page posts treasury's LC/SKBDN Excel file; every row goes in, or none. |
| [ap_instrument_open](functions/ap_instrument_open.md) | The holder of the Edit level of `rbac.LC` records that the bank opened an LC or SKBDN, with what it holds against it. |
| [ap_instrument_opened](functions/ap_instrument_opened.md) | The LC and SKBDN the bank opened, with the collateral, expiry and status it holds for each (`_register_rows`). |
| [ap_instrument_register](functions/ap_instrument_register.md) | The LC and SKBDN still outstanding: the bank has not opened them (`_register_rows`). |
| [ap_instrument_template](functions/ap_instrument_template.md) | - |
| [ap_instrument_unopen](functions/ap_instrument_unopen.md) | The holder of the Edit level of `rbac.LC` takes back that the bank opened a document: it is outstanding again. |
| [ap_sync_erp](functions/ap_sync_erp.md) | Treasury pulls draft payments, and re-reads synced ones, now instead of waiting for the ETL run. |
| [ap_sync_erp_status](functions/ap_sync_erp_status.md) | - |
| [batch_lines_table_spec](functions/batch_lines_table_spec.md) | The lines of a draft or a recorded proposal as a table, ten to a page, with the component's own numbered foot. |
| [batch_table_spec](functions/batch_table_spec.md) | The proposal list as a table; the people offered under "Created by" are those who made one of `batches`. |
| [benford_analytics_dashboard](functions/benford_analytics_dashboard.md) | Benford Analysis Dashboard |
| [chart_data_api](functions/chart_data_api.md) | Generic chart data API endpoint |
| [commitment_analytics_api](functions/commitment_analytics_api.md) | Commitment Analytics API endpoint |
| [commitment_analytics_dashboard](functions/commitment_analytics_dashboard.md) | Commitment Analytics Dashboard |
| [concentration_analytics_dashboard](functions/concentration_analytics_dashboard.md) | Concentration Analytics Dashboard |
| [currency_analytics_api](functions/currency_analytics_api.md) | Currency Analytics API endpoint |
| [currency_analytics_dashboard](functions/currency_analytics_dashboard.md) | Currency Analytics Dashboard |
| [data_quality_api](functions/data_quality_api.md) | Data Quality API endpoint |
| [data_quality_dashboard](functions/data_quality_dashboard.md) | Data Quality Dashboard |
| [delete_confirm_text](functions/delete_confirm_text.md) | What the Delete AP button asks before it posts: the installments that go with the AP, and what its `DeletionPlan` takes with it (the proposals it leaves, the answers lost with its lines, the manual payments with their total). |
| [discard_confirm_text](functions/discard_confirm_text.md) | The question the Discard button asks before it deletes a proposal named `label` (`PaymentBatch.label`), which holds `line_count` lines. |
| [duplicate_analytics_dashboard](functions/duplicate_analytics_dashboard.md) | Duplicate Detection Dashboard |
| [erp_payments_table_spec](functions/erp_payments_table_spec.md) | The ERP payments of one AP as a table; `summary` is `APEntry.erp_payment_summary()` of that AP. |
| [executive_kpi_api](functions/executive_kpi_api.md) | Executive KPI API endpoint |
| [executive_kpi_dashboard](functions/executive_kpi_dashboard.md) | Executive KPI Dashboard - First page management sees |
| [executive_narrative_api](functions/executive_narrative_api.md) | Executive Narrative API endpoint |
| [executive_narrative_dashboard](functions/executive_narrative_dashboard.md) | Executive Narrative Dashboard |
| [forecast_analytics_api](functions/forecast_analytics_api.md) | Forecast Analytics API endpoint |
| [forecast_analytics_dashboard](functions/forecast_analytics_dashboard.md) | Forecast Analytics Dashboard |
| [get_cached_analytics](functions/get_cached_analytics.md) | Get cached analytics data or compute if expired |
| [import_notes](functions/import_notes.md) | What a logged import says of its numbers, read from its rows: the one place the words come from, so the page right after the import and the page of that import in the history say the same. |
| [installment_manual_payment](functions/installment_manual_payment.md) | Treasury records an approved LC/SKBDN installment as paid, or takes that back. |
| [main_dashboard](functions/main_dashboard.md) | Main Executive Dashboard combining everything |
| [open_ap_schedule](functions/open_ap_schedule.md) | What the open APs still owe per day in IDR, for the cash flow timeline. |
| [payment_batch_action](functions/payment_batch_action.md) | Every state change of one batch, chosen by the `action` field. |
| [payment_batch_add](functions/payment_batch_add.md) | The selected APs into a draft payment proposal; answers JSON for the dialog. |
| [payment_batch_allocation_days](functions/payment_batch_allocation_days.md) | The days an allocation can be chosen from that match `q`, newest first: the source of the dropdown on the card. |
| [payment_batch_detail](functions/payment_batch_detail.md) | Draft: Treasury's line list. Under Treasury review, in review and finalized: the approval matrix. Recorded: the line list, closed. |
| [payment_batch_due_rows](functions/payment_batch_due_rows.md) | Only the table of answers due on `payment_batch_list`: the answer to its Group by and page numbers. Without an endpoint of its own the table asked the page, and the whole page was drawn inside the table's wrapper. |
| [payment_batch_history](functions/payment_batch_history.md) | What happened to a proposal, in order of time: who did what, when. A page that only reads, open to whoever opens the proposal. |
| [payment_batch_import](functions/payment_batch_import.md) | Treasury's weekly list of payment numbers, pasted or uploaded. |
| [payment_batch_import_history](functions/payment_batch_import_history.md) | Only the history table of `payment_batch_import`: the answer to a page number, a search or a sort. |
| [payment_batch_import_run](functions/payment_batch_import_run.md) | One import as it was logged: who sent it, when, and what each number became. |
| [payment_batch_import_template](functions/payment_batch_import_template.md) | - |
| [payment_batch_lines](functions/payment_batch_lines.md) | Every line of one batch, for the dialog that confirms all of them, asked for when that dialog opens. |
| [payment_batch_list](functions/payment_batch_list.md) | Every proposal, drafts included; which to look at is for the reader to filter. |
| [payment_batch_matrix_pdf](functions/payment_batch_matrix_pdf.md) | The whole approval matrix of a batch in review or finalized, as a PDF: who may open the page may download it. |
| [payment_batch_rows](functions/payment_batch_rows.md) | Only the table of `payment_batch_list`: the answer to a page number, so the filter panel above it stays as it is. |
| [payment_batch_vendor_invoices](functions/payment_batch_vendor_invoices.md) | The invoices (APs) of one vendor of a proposal, paid or not: what opens under the vendor of a matrix line. |
| [payment_batch_xlsx](functions/payment_batch_xlsx.md) | The lines of a proposal at any stage, draft and recorded included, as a workbook: who may open the page may download it. |
| [places_of_run](functions/places_of_run.md) | The places the numbers of a logged import went, as the columns of the box and of the page of the import. |
| [recommendations_api](functions/recommendations_api.md) | Recommendations API endpoint |
| [recommendations_dashboard](functions/recommendations_dashboard.md) | AI Recommendations Dashboard |
| [risk_analytics_dashboard](functions/risk_analytics_dashboard.md) | Risk Analytics Dashboard with search, filter, and pagination |
| [risk_heatmap_view](functions/risk_heatmap_view.md) | Age (days since treasury received the document) against IDR amount. |
| [scf_scope](functions/scf_scope.md) | - |
| [status_scope](functions/status_scope.md) | The status control of the AP list and of a vendor's AP table, declared once so the two cannot differ. |
| [ties_token](functions/ties_token.md) | A digest of the pairs shown to treasury, which the confirmation posts back. |
| [vendor_analytics_api](functions/vendor_analytics_api.md) | Vendor Analytics API endpoint |
| [vendor_analytics_dashboard](functions/vendor_analytics_dashboard.md) | Vendor Analytics Dashboard |
| [vendor_aps](functions/vendor_aps.md) | Only the APs table of `vendor_detail`: the answer to a page number, so the rest of the page stays as it is. |
| [vendor_detail](functions/vendor_detail.md) | One vendor, in two tabs: its APs, and Treasury's anomalies with every verification. |
| [vendor_distinct](functions/vendor_distinct.md) | Treasury says the two vendors are not the same, so the pair is not offered again (`VendorDistinct.mark`). |
| [vendor_group](functions/vendor_group.md) | Treasury says `other` is the same vendor as `keep`, written another way: its APs move to `keep` (`Vendor.group`). |
| [vendor_history](functions/vendor_history.md) | Only the history table of `vendor_detail`: the answer to a page number, so the rest of the page stays as it is. |
| [vendor_list](functions/vendor_list.md) | The vendors Treasury verifies: those with an open anomaly first, then the ones still owed most. |
| [vendor_review](functions/vendor_review.md) | Treasury records one verification of a vendor, one action per button. |
| [vendor_rows](functions/vendor_rows.md) | Only the table of `vendor_list`: the answer to a page number, so the filter panel above it stays as it is. |
| [vendor_table_spec](functions/vendor_table_spec.md) | The vendor list as a table. |
| [vendor_trend_api](functions/vendor_trend_api.md) | Vendor trend API endpoint |
| [warm_default_list](functions/warm_default_list.md) | Work out the list a person gets by opening it with no filter, so the first one to open it after the data changed does not wait for it. |

## Attributes

| Attribute | Description |
| :--- | :--- |
| [ALLOCATION_DAYS](attributes/ALLOCATION_DAYS.md) | - |
| [answer_deadline_table_spec](attributes/answer_deadline_table_spec.md) | - |
| [attention_table_spec](attributes/attention_table_spec.md) | - |
| [BALANCE_REFRESH](attributes/BALANCE_REFRESH.md) | - |
| [BATCH_LINES_PER_PAGE](attributes/BATCH_LINES_PER_PAGE.md) | - |
| [BATCH_ROWS_PER_PAGE](attributes/BATCH_ROWS_PER_PAGE.md) | - |
| [BATCH_STATUSES](attributes/BATCH_STATUSES.md) | - |
| [DECISION_REFRESH](attributes/DECISION_REFRESH.md) | - |
| [DEFAULT_STATUS_PICK](attributes/DEFAULT_STATUS_PICK.md) | - |
| [DEFAULT_VIEW](attributes/DEFAULT_VIEW.md) | - |
| [DISPUTED](attributes/DISPUTED.md) | - |
| [DRAFT_REFRESH](attributes/DRAFT_REFRESH.md) | - |
| [DRAFT_SEARCH_ABOVE](attributes/DRAFT_SEARCH_ABOVE.md) | - |
| [ENTRIES_PER_PAGE](attributes/ENTRIES_PER_PAGE.md) | - |
| [ERP_PAYMENTS_PAGE_SIZE](attributes/ERP_PAYMENTS_PAGE_SIZE.md) | - |
| [ERP_PAYMENTS_TABLE_ID](attributes/ERP_PAYMENTS_TABLE_ID.md) | - |
| [FIGURES](attributes/FIGURES.md) | - |
| [import_history_table_spec](attributes/import_history_table_spec.md) | - |
| [IMPORTS_PER_PAGE](attributes/IMPORTS_PER_PAGE.md) | - |
| [IN_PLACE_ACTIONS](attributes/IN_PLACE_ACTIONS.md) | - |
| [LINE_REFRESH](attributes/LINE_REFRESH.md) | - |
| [LINE_STATES](attributes/LINE_STATES.md) | - |
| [LINES_SWAP](attributes/LINES_SWAP.md) | - |
| [LINK_CHOICES](attributes/LINK_CHOICES.md) | - |
| [logger](attributes/logger.md) | - |
| [MATRIX_CHUNK](attributes/MATRIX_CHUNK.md) | - |
| [MAX_RESUMES](attributes/MAX_RESUMES.md) | - |
| [NO_ANOMALY_PICKED](attributes/NO_ANOMALY_PICKED.md) | - |
| [NO_FINDING](attributes/NO_FINDING.md) | - |
| [NO_PAYMENT_METHOD](attributes/NO_PAYMENT_METHOD.md) | - |
| [NOTHING_TICKED](attributes/NOTHING_TICKED.md) | - |
| [NOTHING_TO_SPLIT](attributes/NOTHING_TO_SPLIT.md) | - |
| [PAID_TO_VENDOR](attributes/PAID_TO_VENDOR.md) | - |
| [PANEL_CHUNK](attributes/PANEL_CHUNK.md) | - |
| [PANEL_ROWS_FIELD](attributes/PANEL_ROWS_FIELD.md) | - |
| [PANEL_STATUSES](attributes/PANEL_STATUSES.md) | - |
| [PAYMENT_SEARCH_FIELDS](attributes/PAYMENT_SEARCH_FIELDS.md) | - |
| [PLACE_NUMBERS](attributes/PLACE_NUMBERS.md) | - |
| [PROPOSALS_PER_PAGE](attributes/PROPOSALS_PER_PAGE.md) | - |
| [SCF_ALL](attributes/SCF_ALL.md) | - |
| [SCF_PICKS](attributes/SCF_PICKS.md) | - |
| [SEEN_IN_PLACE_ACTIONS](attributes/SEEN_IN_PLACE_ACTIONS.md) | - |
| [STALE_TICK](attributes/STALE_TICK.md) | - |
| [STATUS_PICKS](attributes/STATUS_PICKS.md) | - |
| [SUBMIT_ACTIONS](attributes/SUBMIT_ACTIONS.md) | - |
| [SUGGESTION_LIMIT](attributes/SUGGESTION_LIMIT.md) | - |
| [UNKNOWN_ACTION](attributes/UNKNOWN_ACTION.md) | - |
| [VENDOR_APS_PER_PAGE](attributes/VENDOR_APS_PER_PAGE.md) | - |
| [VENDOR_INVOICES_SHOWN](attributes/VENDOR_INVOICES_SHOWN.md) | - |
| [VENDOR_REVIEWS_PER_PAGE](attributes/VENDOR_REVIEWS_PER_PAGE.md) | - |
| [VENDORS_PER_PAGE](attributes/VENDORS_PER_PAGE.md) | - |
| [VOUCHER_VIEW](attributes/VOUCHER_VIEW.md) | - |
