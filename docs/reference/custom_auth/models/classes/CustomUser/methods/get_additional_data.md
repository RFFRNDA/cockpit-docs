# get_additional_data

What `auditlog` keeps on each row of this person: the roles held when the row was written. The delete row reads it before the delete removes them (`audit.batch`), so it says what the person held when they went.

## Definition

- **Type:** Method
- **Namespace:** `custom_auth.models`
- **Class:** `CustomUser`

```python
def get_additional_data()
```
