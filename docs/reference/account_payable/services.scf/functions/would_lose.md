# would_lose

`(by_line, by_list)`: two `Counter`s (a pk that costs no AP reads 0) of how many APs stop being marked SCF if that one line, or that one list with all its lines, is deleted. An AP loses the mark when every line that carries one of its BTDs is among the deleted ones. Reads the lines the way `marks` does, every line of every list.

## Definition

- **Type:** Function
- **Namespace:** `account_payable.services.scf`

```python
def would_lose()
```
