# download_filename

The name of a file made from this proposal: its title as people see it, then `extension` ('xlsx', 'pdf').

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `PaymentBatch`

```python
def download_filename(extension)
```

## Remarks

The one rule for every file of a proposal, so the workbook and the PDF of one proposal differ only by their ending.
The title is what the page and the PDF show (`ship_monitor.download_names.file_name` clears what a file name cannot
hold); a title with nothing else left is named by the proposal's number.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `extension` | - | - |
