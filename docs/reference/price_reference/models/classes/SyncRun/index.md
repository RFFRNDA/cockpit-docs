# SyncRun

One refresh from the purchase records, and where the next one starts.

## Definition

- **Type:** Class
- **Namespace:** `price_reference.models`
- **Bases:** `models.Model`

```python
class SyncRun
```

## Remarks

WHY A ROW AND NOT A TIMESTAMP ON THE COMPONENTS
------------------------------------------------
`Component.refreshed_at` says when a row was last written, which is not the
same question. A run that read everything and changed nothing leaves every`refreshed_at` where it was, so the next run would read the same months over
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

## Attributes

| Attribute | Description |
| :--- | :--- |
| [components_written](attributes/components_written.md) | - |
| [finished_at](attributes/finished_at.md) | - |
| [lines_read](attributes/lines_read.md) | - |
| [observations_written](attributes/observations_written.md) | - |
| [queries](attributes/queries.md) | - |
| [read_since](attributes/read_since.md) | - |
| [started_at](attributes/started_at.md) | - |
| [triggered_by](attributes/triggered_by.md) | - |
| [watermark](attributes/watermark.md) | - |
| [WATERMARK_MARGIN](attributes/WATERMARK_MARGIN.md) | - |

## Methods

| Method | Description |
| :--- | :--- |
| [last_watermark](methods/last_watermark.md) | Where a run that only wants what changed should begin reading. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |
