# clean

The epic and sprint of a story belong to the story's own project.

## Definition

- **Type:** Method
- **Namespace:** `agile.models`
- **Class:** `UserStory`

```python
def clean()
```

## Remarks

`project` stays a column because a story may have neither. Django has no
composite FK, so the rule lives here, and the forms only offer rows of
the chosen project. A story with bugs filed under its project does not
move away from them.
