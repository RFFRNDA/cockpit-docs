# Functions (account_payable.views)

| Function | Description |
| :--- | :--- |
| [abc_analytics_dashboard](abc_analytics_dashboard.md) | ABC Classification Dashboard |
| [agent_figure](agent_figure.md) | The rows one figure of an AP Agent card was counted from, the columns it reads highlighted. |
| [agent_source](agent_source.md) | A row the AP Agent cites, on the page that shows it now, with the row as the fragment. |
| [allocation_day_label](allocation_day_label.md) | `2026-11-10 · Rp 5.000.000 Kas BNI, USD 1.000`: a day and what stands on it, each row as the card writes it. |
| [analytics_stage](analytics_stage.md) | The APs one payment stage of one period counts, which the stages tile's proof and bar open. |
| [ap_add](ap_add.md) | Treasury adds one non-ERP payable by hand (an LC, SKBDN, ...): one full installment. |
| [ap_add_suggest](ap_add_suggest.md) | Up to `SUGGESTION_LIMIT` vendor names or project codes holding `q`, for the Add AP form's suggestions. |
| [ap_attention](ap_attention.md) | What waits for Treasury to look at (`services.attention`): payments the sync held out of the AP list, payments in an AP that ERP reads as no payable, approvals on hold, the lines of an Obligo list that the payments do not bear out, the documents of a facility usage list that the APs and ERP do not bear out, and vendors whose names read alike (`vendor_group` and `vendor_distinct` answer those). |
| [ap_attention_rows](ap_attention_rows.md) | Only the table of `ap_attention`: the answer to a page number. |
| [ap_batch_rows](ap_batch_rows.md) | One page of the APs selected for a batch, with what each would add: the body of the add-to-batch dialog. |
| [ap_entry_apply_ties](ap_entry_apply_ties.md) | Treasury confirms the ties the AP's page suggested, with one button, and comes back to that page. |
| [ap_entry_delete](ap_entry_delete.md) | The holder of the Delete level of `rbac.LC` deletes a payable that was added here, with its installments. |
| [ap_entry_detail_view](ap_entry_detail_view.md) | One AP: its ERP payments, installments and risk. For payment approval members and analytics readers. |
| [ap_entry_edit](ap_entry_edit.md) | The holder of the Edit level of `rbac.LC` changes a payable that was added here (an LC, SKBDN, ...): the Add AP form, filled in with what it holds. |
| [ap_entry_list](ap_entry_list.md) | AP entries with search, filters and pagination; treasury also builds batches here. |
| [ap_entry_panel](ap_entry_panel.md) | One AP in a modal: its facts and installments. Treasury edits the installments still free to change. |
| [ap_entry_rows](ap_entry_rows.md) | Only the table of `ap_entry_list`: the answer to a page number, so the filter panel above it stays as it is. |
| [ap_entry_selectable](ap_entry_selectable.md) | The ids select all picks: every AP the list's filters keep that can still go into a batch, not only the page on screen. |
| [ap_entry_table_spec](ap_entry_table_spec.md) | The AP list as a table: its head, the filters of its panel and its page foot are all read from here. |
| [ap_erp_payment_rows](ap_erp_payment_rows.md) | Only the table of `ap_erp_payments`: the answer to a page number, so the panel above it stays as it is. |
| [ap_erp_payments](ap_erp_payments.md) | The ERP payments of one AP, filter panel and table, as the answer to the lazy load inside the AP modal or on the AP's detail page, and to its Apply Filter. |
| [ap_erp_payments_page](ap_erp_payments_page.md) | The ERP payments of one AP as a page of its own, for a browser that runs no scripts. |
| [ap_instrument_import](ap_instrument_import.md) | Where the Add AP page posts treasury's LC/SKBDN Excel file; every row goes in, or none. |
| [ap_instrument_open](ap_instrument_open.md) | The holder of the Edit level of `rbac.LC` records that the bank opened an LC or SKBDN, with what it holds against it. |
| [ap_instrument_opened](ap_instrument_opened.md) | The LC and SKBDN the bank opened, with the collateral, expiry and status it holds for each (`_register_rows`). |
| [ap_instrument_register](ap_instrument_register.md) | The LC and SKBDN still outstanding: the bank has not opened them (`_register_rows`). |
| [ap_instrument_template](ap_instrument_template.md) | Mengirimkan unduhan berkas template Excel kosong untuk impor AP LC/SKBDN kepada pemegang izin tambah `rbac.LC`. |
| [ap_instrument_unopen](ap_instrument_unopen.md) | The holder of the Edit level of `rbac.LC` takes back that the bank opened a document: it is outstanding again. |
| [ap_sync_erp](ap_sync_erp.md) | Treasury pulls draft payments, and re-reads synced ones, now instead of waiting for the ETL run. |
| [ap_sync_erp_status](ap_sync_erp_status.md) | Mengembalikan status progres sinkronisasi ERP AP yang sedang berlangsung melalui `erp_run.status_view`. |
| [batch_lines_table_spec](batch_lines_table_spec.md) | The lines of a draft or a recorded proposal as a table, ten to a page, with the component's own numbered foot. |
| [batch_table_spec](batch_table_spec.md) | The proposal list as a table; the people offered under "Created by" are those who made one of `batches`. |
| [benford_analytics_dashboard](benford_analytics_dashboard.md) | Benford Analysis Dashboard |
| [chart_data_api](chart_data_api.md) | Generic chart data API endpoint |
| [commitment_analytics_api](commitment_analytics_api.md) | Commitment Analytics API endpoint |
| [commitment_analytics_dashboard](commitment_analytics_dashboard.md) | Commitment Analytics Dashboard |
| [concentration_analytics_dashboard](concentration_analytics_dashboard.md) | Concentration Analytics Dashboard |
| [currency_analytics_api](currency_analytics_api.md) | Currency Analytics API endpoint |
| [currency_analytics_dashboard](currency_analytics_dashboard.md) | Currency Analytics Dashboard |
| [data_quality_api](data_quality_api.md) | Data Quality API endpoint |
| [data_quality_dashboard](data_quality_dashboard.md) | Data Quality Dashboard |
| [delete_confirm_text](delete_confirm_text.md) | What the Delete AP button asks before it posts: the installments that go with the AP, and what its `DeletionPlan` takes with it (the proposals it leaves, the answers lost with its lines, the manual payments with their total). |
| [discard_confirm_text](discard_confirm_text.md) | The question the Discard button asks before it deletes a proposal named `label` (`PaymentBatch.label`), which holds `line_count` lines. |
| [duplicate_analytics_dashboard](duplicate_analytics_dashboard.md) | Duplicate Detection Dashboard |
| [erp_payments_table_spec](erp_payments_table_spec.md) | The ERP payments of one AP as a table; `summary` is `APEntry.erp_payment_summary()` of that AP. |
| [executive_kpi_api](executive_kpi_api.md) | Executive KPI API endpoint |
| [executive_kpi_dashboard](executive_kpi_dashboard.md) | Executive KPI Dashboard - First page management sees |
| [executive_narrative_api](executive_narrative_api.md) | Executive Narrative API endpoint |
| [executive_narrative_dashboard](executive_narrative_dashboard.md) | Executive Narrative Dashboard |
| [forecast_analytics_api](forecast_analytics_api.md) | Forecast Analytics API endpoint |
| [forecast_analytics_dashboard](forecast_analytics_dashboard.md) | Forecast Analytics Dashboard |
| [get_cached_analytics](get_cached_analytics.md) | Get cached analytics data or compute if expired |
| [import_notes](import_notes.md) | What a logged import says of its numbers, read from its rows: the one place the words come from, so the page right after the import and the page of that import in the history say the same. |
| [installment_manual_payment](installment_manual_payment.md) | Treasury records an approved LC/SKBDN installment as paid, or takes that back. |
| [main_dashboard](main_dashboard.md) | Main Executive Dashboard combining everything |
| [open_ap_schedule](open_ap_schedule.md) | What the open APs still owe per day in IDR, for the cash flow timeline. |
| [payment_batch_action](payment_batch_action.md) | Every state change of one batch, chosen by the `action` field. |
| [payment_batch_add](payment_batch_add.md) | The selected APs into a draft payment proposal; answers JSON for the dialog. |
| [payment_batch_allocation_days](payment_batch_allocation_days.md) | The days an allocation can be chosen from that match `q`, newest first: the source of the dropdown on the card. |
| [payment_batch_detail](payment_batch_detail.md) | Draft: Treasury's line list. Under Treasury review, in review and finalized: the approval matrix. Recorded: the line list, closed. |
| [payment_batch_due_rows](payment_batch_due_rows.md) | Only the table of answers due on `payment_batch_list`: the answer to its Group by and page numbers. Without an endpoint of its own the table asked the page, and the whole page was drawn inside the table's wrapper. |
| [payment_batch_history](payment_batch_history.md) | What happened to a proposal, in order of time: who did what, when. A page that only reads, open to whoever opens the proposal. |
| [payment_batch_import](payment_batch_import.md) | Treasury's weekly list of payment numbers, pasted or uploaded. |
| [payment_batch_import_history](payment_batch_import_history.md) | Only the history table of `payment_batch_import`: the answer to a page number, a search or a sort. |
| [payment_batch_import_run](payment_batch_import_run.md) | One import as it was logged: who sent it, when, and what each number became. |
| [payment_batch_import_template](payment_batch_import_template.md) | Mengirimkan unduhan berkas template Excel kosong untuk impor daftar nomor pembayaran. |
| [payment_batch_lines](payment_batch_lines.md) | Every line of one batch, for the dialog that confirms all of them, asked for when that dialog opens. |
| [payment_batch_list](payment_batch_list.md) | Every proposal, drafts included; which to look at is for the reader to filter. |
| [payment_batch_matrix_pdf](payment_batch_matrix_pdf.md) | The whole approval matrix of a batch in review or finalized, as a PDF: who may open the page may download it. |
| [payment_batch_rows](payment_batch_rows.md) | Only the table of `payment_batch_list`: the answer to a page number, so the filter panel above it stays as it is. |
| [payment_batch_vendor_invoices](payment_batch_vendor_invoices.md) | The invoices (APs) of one vendor of a proposal, paid or not: what opens under the vendor of a matrix line. |
| [payment_batch_xlsx](payment_batch_xlsx.md) | The lines of a proposal at any stage, draft and recorded included, as a workbook: who may open the page may download it. |
| [places_of_run](places_of_run.md) | The places the numbers of a logged import went, as the columns of the box and of the page of the import. |
| [recommendations_api](recommendations_api.md) | Recommendations API endpoint |
| [recommendations_dashboard](recommendations_dashboard.md) | AI Recommendations Dashboard |
| [risk_analytics_dashboard](risk_analytics_dashboard.md) | Risk Analytics Dashboard with search, filter, and pagination |
| [risk_heatmap_view](risk_heatmap_view.md) | Age (days since treasury received the document) against IDR amount. |
| [scf_scope](scf_scope.md) | Mendeklarasikan filter cakupan `ScfScope` dengan pilihan semua, SCF, dan non-SCF untuk daftar AP. |
| [status_scope](status_scope.md) | The status control of the AP list and of a vendor's AP table, declared once so the two cannot differ. |
| [ties_token](ties_token.md) | A digest of the pairs shown to treasury, which the confirmation posts back. |
| [vendor_analytics_api](vendor_analytics_api.md) | Vendor Analytics API endpoint |
| [vendor_analytics_dashboard](vendor_analytics_dashboard.md) | Vendor Analytics Dashboard |
| [vendor_aps](vendor_aps.md) | Only the APs table of `vendor_detail`: the answer to a page number, so the rest of the page stays as it is. |
| [vendor_detail](vendor_detail.md) | One vendor, in two tabs: its APs, and Treasury's anomalies with every verification. |
| [vendor_distinct](vendor_distinct.md) | Treasury says the two vendors are not the same, so the pair is not offered again (`VendorDistinct.mark`). |
| [vendor_group](vendor_group.md) | Treasury says `other` is the same vendor as `keep`, written another way: its APs move to `keep` (`Vendor.group`). |
| [vendor_history](vendor_history.md) | Only the history table of `vendor_detail`: the answer to a page number, so the rest of the page stays as it is. |
| [vendor_list](vendor_list.md) | The vendors Treasury verifies: those with an open anomaly first, then the ones still owed most. |
| [vendor_review](vendor_review.md) | Treasury records one verification of a vendor, one action per button. |
| [vendor_rows](vendor_rows.md) | Only the table of `vendor_list`: the answer to a page number, so the filter panel above it stays as it is. |
| [vendor_table_spec](vendor_table_spec.md) | The vendor list as a table. |
| [vendor_trend_api](vendor_trend_api.md) | Vendor trend API endpoint |
| [warm_default_list](warm_default_list.md) | Work out the list a person gets by opening it with no filter, so the first one to open it after the data changed does not wait for it. |
