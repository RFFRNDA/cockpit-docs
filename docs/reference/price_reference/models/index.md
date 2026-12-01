# price_reference.models

What PT PAL has actually paid for a component, made searchable.

## Definition

- **Type:** Module
- **Module:** Price Reference
- **Namespace:** `price_reference.models`

## Remarks

WHY THIS IS TWO TABLES AND NOT ONE
-----------------------------------
`Component` is the thing you search for; `PurchaseObservation` is the evidence
behind every number it shows. Splitting them is not normalisation for its own
sake: a unit price without its date, quantity, vendor and unit of measure is a
number that will be used wrongly. The rollup on `Component` exists so the search
list can be rendered from one query, and every figure in it can be traced to the
observations that produced it.

WHY THE SOURCE MARKER IS A PAIR AND NOT A SINGLE ERP ID
--------------------------------------------------------

Purchase order lines are the only populated price source in the ERP today, but
they are not the only one that exists. Vendor quotation lines carry the same
shape (product, quantity, unit price, currency) and are filling up slowly. When
that source becomes worth reading, its rows land in the same table under a
different `source_table` and nothing here needs a migration.

The pair also answers the question a rerun has to answer: which rows are mine.
Rows without a marker were not written by the loader and are never touched by
it, following the same rule as the cash flow ETL in `finance`.

WHY A HAND-TYPED PRICE IS A SOURCE AND NOT A FLAG
--------------------------------------------------

The whole value of these tables is one sentence: this is what was actually paid.
A number somebody typed does not answer that, and a number somebody typed that
cannot be told apart from one that came off a purchase order destroys the
sentence for every row at once.

So hand-typed rows are not a boolean on an ERP row, they are rows of their own
under `SOURCE_MANUAL`, with no `source_id` because there is no external record
for them to be the local copy of. They carry who typed them and where the figure
came from, they show their origin on screen next to the number, and no ETL run
matches, updates or prunes them. What they buy in return is the one thing the
purchase history cannot cover: a component nobody has bought yet.
`source_id` is therefore nullable, and the uniqueness constraint over`(source_table, source_id)` stops applying to them, which is correct rather than
convenient. Two purchase order lines with the same id are the same line; two
quotations typed on the same day are two quotations.

DECIMAL WIDTH
-------------

Unit prices are IDR more often than not, and IDR unit prices reach eleven or
twelve digits. `max_digits=20` with four decimal places leaves sixteen digits in
front, which covers that with room to spare, and keeps enough behind the point
for currencies quoted in fractions of a cent. The transform rejects anything
wider instead of letting the database raise, because a rejected row is reported
and a raised row stops the run.

## Classes

| Class | Description |
| :--- | :--- |
| [Component](classes/Component/index.md) | One purchasable item, with a summary of the last price paid for it. |
| [PurchaseObservation](classes/PurchaseObservation/index.md) | One price that was actually paid, on one purchase order line. |
| [SearchLog](classes/SearchLog/index.md) | One search someone ran, and how many rows came back. |
| [SyncRun](classes/SyncRun/index.md) | One refresh from the purchase records, and where the next one starts. |

## Attributes

| Attribute | Description |
| :--- | :--- |
| [SOURCE_LABELS](attributes/SOURCE_LABELS.md) | Pemetaan konstanta penanda sumber ke label keterangannya untuk ditampilkan di antarmuka. |
| [SOURCE_MANUAL](attributes/SOURCE_MANUAL.md) | Penanda sumber `'manual'` untuk komponen atau observasi harga yang dimasukkan atau diunggah secara manual. |
| [SOURCE_PRODUCT](attributes/SOURCE_PRODUCT.md) | Penanda sumber `'product_product'` untuk komponen yang disinkronkan dari tabel produk ERP. |
| [SOURCE_PURCHASE_ORDER_LINE](attributes/SOURCE_PURCHASE_ORDER_LINE.md) | Penanda sumber `'purchase_order_line'` untuk observasi harga yang berasal dari baris PO ERP. |
