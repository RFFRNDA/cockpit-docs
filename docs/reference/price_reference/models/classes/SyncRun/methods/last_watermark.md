# last_watermark

Where a run that only wants what changed should begin reading.

## Definition

- **Type:** Method
- **Namespace:** `price_reference.models`
- **Class:** `SyncRun`

```python
def last_watermark()
```

## Remarks

The most recent watermark of any kind, not the most recent run: a run
that failed leaves none, and the one before it is still the last point
everything was known to be accounted for.
