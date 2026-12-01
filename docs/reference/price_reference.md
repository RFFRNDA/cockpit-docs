# price_reference

## `price_reference.models`

What PT PAL has actually paid for a component, made searchable.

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

`source_id` is therefore nullable, and the uniqueness constraint over
`(source_table, source_id)` stops applying to them, which is correct rather than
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

### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `Component` | One purchasable item, with a summary of the last price paid for it. |
| `PurchaseObservation` | One price that was actually paid, on one purchase order line. |
| `SearchLog` | One search someone ran, and how many rows came back. |
| `SyncRun` | One refresh from the purchase records, and where the next one starts. |

| Attribute | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `SOURCE_LABELS` | - | - |
| `SOURCE_MANUAL` | - | - |
| `SOURCE_PRODUCT` | - | - |
| `SOURCE_PURCHASE_ORDER_LINE` | - | - |

### `class price_reference.models.Component`

```python
class Component
```

**Bases:** `models.Model`

One purchasable item, with a summary of the last price paid for it.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `code` | - | - |
| `is_manual` | `bool` | - |
| `last_currency` | - | - |
| `last_purchase_date` | - | - |
| `last_unit_price` | - | - |
| `last_uom_name` | - | - |
| `manual_count` | - | - |
| `name` | - | - |
| `objects` | - | - |
| `observation_count` | - | - |
| `refreshed_at` | - | - |
| `source_id` | - | - |
| `source_label` | `str` | - |
| `source_table` | - | - |
| `uom_name` | - | - |

### `class price_reference.models.PurchaseObservation`

```python
class PurchaseObservation
```

**Bases:** `models.Model`

One price that was actually paid, on one purchase order line.

Everything here is reported next to the number on screen. The unit of
measure is not decoration: a purchase order may be priced per metre while
the item is stocked per roll, and the two figures are not comparable.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `component` | - | - |
| `currency` | - | - |
| `entered_at` | - | - |
| `entered_by` | - | - |
| `is_manual` | `bool` | - |
| `note` | - | - |
| `objects` | - | - |
| `order_date` | - | - |
| `order_ref` | - | - |
| `order_state` | - | - |
| `quantity` | - | - |
| `source_id` | - | - |
| `source_label` | `str` | - |
| `source_table` | - | - |
| `unit_price` | - | - |
| `uom_name` | - | - |
| `vendor_name` | - | - |

### `class price_reference.models.SearchLog`

```python
class SearchLog
```

**Bases:** `models.Model`

One search someone ran, and how many rows came back.

This is the only way to find out how much of what people look for is not in
the purchase history at all. Asking that question directly gets an estimate;
counting the searches that returned nothing gets a number. It records the
text typed and the size of the answer, not who typed it, because the
question is about coverage rather than about people.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `query` | - | - |
| `result_count` | - | - |
| `searched_at` | - | - |

### `class price_reference.models.SyncRun`

```python
class SyncRun
```

**Bases:** `models.Model`

One refresh from the purchase records, and where the next one starts.

WHY A ROW AND NOT A TIMESTAMP ON THE COMPONENTS
------------------------------------------------

`Component.refreshed_at` says when a row was last written, which is not the
same question. A run that read everything and changed nothing leaves every
`refreshed_at` where it was, so the next run would read the same months over
again; and a component deleted in the ERP has no row left to carry the
answer at all. What the next run needs is when the last one *looked*, and
only the run itself can say that.

WHY THE WATERMARK IS BEHIND THE START TIME
-------------------------------------------

A run takes minutes, and rows change during them. A row edited after the
reading started but before it finished may or may not have been seen, and
its `write_date` is inside the run's own window either way. Starting the
next run a little before this one began costs a few rows read twice, which
the source markers make harmless, and buys the guarantee nothing falls into
the gap. `WATERMARK_MARGIN` is that step back.

WHY ONLY A COMPLETED FULL PULL MOVES IT
----------------------------------------

A run stopped by `--limit`, or one that failed halfway, read part of the
table. Recording a watermark for it would tell the next run that everything
up to that point is accounted for, and the lines it never reached would
never be read again by any run. So `watermark` stays null unless the run
finished and covered what it claimed to.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `WATERMARK_MARGIN` | - | - |
| `components_written` | - | - |
| `finished_at` | - | - |
| `lines_read` | - | - |
| `observations_written` | - | - |
| `queries` | - | - |
| `read_since` | - | - |
| `started_at` | - | - |
| `triggered_by` | - | - |
| `watermark` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `last_watermark` | Where a run that only wants what changed should begin reading. |

##### `last_watermark`

```python
def last_watermark()
```

Where a run that only wants what changed should begin reading.

The most recent watermark of any kind, not the most recent run: a run
that failed leaves none, and the one before it is still the last point
everything was known to be accounted for.

## `price_reference.views`

Search what has been paid for a component, and see where each number came from.

WHY THE SEARCH BOX IS THE FILTER PANEL
---------------------------------------

Both tables here are declared once as a `TableSpec`, and the column headers, the
filter panel and the paginated footer are all read from that declaration. So the
way to search for a component is the Name and Code filters in the panel, not a
box this page draws for itself. A page that draws its own would have to keep its
box and the declaration saying the same thing, and the two drift.

WHY A SEARCH IS RECORDED
-------------------------

A search that names a component stores the text and how many rows came back.
That is the only way to learn how much of what people look for is not in the
purchase history at all, and the answer decides whether a second price source is
worth building. Asking people that question produces an impression; counting the
empty answers produces a number.

Only the full page records it. The fragment endpoints answer page clicks on a
search that was already recorded, and counting those would turn one question
into as many rows as the asker had patience for.

WHY THE DETAIL PAGE EXISTS
---------------------------

The list can only show one price per component, and one price is exactly the
shape that gets misused. The detail page carries the purchases behind it with
their dates, quantities, units, vendors and currencies, so the figure can be
judged rather than copied.

### Ringkasan Modul

| Function | Ringkasan |
| :--- | :--- |
| `component` | One component and the purchases the price on the list came from. |
| `component_delete` | Remove an item that exists only here, and the prices under it. |
| `component_edit` | Correct an item that exists only here. |
| `component_excel` | The component list as the filter panel currently narrows it. |
| `component_new` | Record an item nobody has bought, so it can be found at all. |
| `component_observations_excel` | Every price recorded against one component, whatever its origin. |
| `component_rows` | The purchases table on its own, fetched a page at a time. |
| `import_prices` | Upload a sheet of quoted prices. |
| `import_template` | An empty sheet with the columns the upload expects. |
| `manual_rows` | The hand-entered table on its own, fetched a page at a time. |
| `observation_delete` | - |
| `observation_edit` | Correct a price somebody typed. Purchase history is not reachable here. |
| `observation_new` | Add one quoted price to a component, whatever the component's origin. |
| `search` | The component list, with the filter panel that searches it. |
| `search_rows` | The component table on its own, fetched a page at a time. |
| `sync` | The page that starts a pull and shows how the last one went. |
| `sync_start` | Light one run, then answer without waiting for it to finish. |
| `sync_status` | - |

| Attribute | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `APP_SLUG` | - | - |
| `SEARCH_PARAMS` | - | - |
| `component_table_spec` | - | - |
| `manual_table_spec` | - | - |
| `observation_table_spec` | - | - |

### `price_reference.views.component`

```python
def price_reference.views.component(request, pk: int)
```

One component and the purchases the price on the list came from.

### `price_reference.views.component_delete`

```python
def price_reference.views.component_delete(request, pk: int)
```

Remove an item that exists only here, and the prices under it.

### `price_reference.views.component_edit`

```python
def price_reference.views.component_edit(request, pk: int)
```

Correct an item that exists only here.

Items that came from the purchase history are not editable, and that is
arithmetic rather than policy: the next sync rewrites them from the source.

### `price_reference.views.component_excel`

```python
def price_reference.views.component_excel(request)
```

The component list as the filter panel currently narrows it.

The filtered queryset, not the page that happens to be open: what someone
asks for when they press the button is the list they just built, not its
first fifteen rows.

### `price_reference.views.component_new`

```python
def price_reference.views.component_new(request)
```

Record an item nobody has bought, so it can be found at all.

The one gap the purchase history cannot close by itself: an item never
ordered has no purchase order line, so no amount of syncing makes it
searchable. Somebody has to say it exists.

### `price_reference.views.component_observations_excel`

```python
def price_reference.views.component_observations_excel(request, pk: int)
```

Every price recorded against one component, whatever its origin.

Both tables on the detail page in one sheet, because the question the file
answers is "what do we know about this item" and splitting the answer across
two files invites one of them to travel alone.

### `price_reference.views.component_rows`

```python
def price_reference.views.component_rows(request, pk: int)
```

The purchases table on its own, fetched a page at a time.

### `price_reference.views.import_prices`

```python
def price_reference.views.import_prices(request)
```

Upload a sheet of quoted prices.

The whole file is checked before the first row is stored. A partly applied
upload is the shape of problem nobody can unpick afterwards, so by default
one unreadable row stops all of it and says which row it was.

### `price_reference.views.import_template`

```python
def price_reference.views.import_template(request)
```

An empty sheet with the columns the upload expects.

### `price_reference.views.manual_rows`

```python
def price_reference.views.manual_rows(request, pk: int)
```

The hand-entered table on its own, fetched a page at a time.

### `price_reference.views.observation_delete`

```python
def price_reference.views.observation_delete(request, pk: int)
```

### `price_reference.views.observation_edit`

```python
def price_reference.views.observation_edit(request, pk: int)
```

Correct a price somebody typed. Purchase history is not reachable here.

### `price_reference.views.observation_new`

```python
def price_reference.views.observation_new(request, pk: int)
```

Add one quoted price to a component, whatever the component's origin.

Attaching to an item that came from the ERP is the ordinary case, not an
exception: the useful thing to record is usually "here is a fresh quotation
for something we have bought before".

### `price_reference.views.search`

```python
def price_reference.views.search(request)
```

The component list, with the filter panel that searches it.

### `price_reference.views.search_rows`

```python
def price_reference.views.search_rows(request)
```

The component table on its own, fetched a page at a time.

Only the table region comes back, so the filter panel and the summary in
the table header are not swapped out along with it.

### `price_reference.views.sync`

```python
def price_reference.views.sync(request)
```

The page that starts a pull and shows how the last one went.

A page of its own rather than a card on the search screen, and that is a
decision rather than a layout accident. The search screen is opened to read
from; a control that rewrites every row on it has no business sitting one
card away from the figures being read.

### `price_reference.views.sync_start`

```python
def price_reference.views.sync_start(request)
```

Light one run, then answer without waiting for it to finish.

### `price_reference.views.sync_status`

```python
def price_reference.views.sync_status(request)
```
