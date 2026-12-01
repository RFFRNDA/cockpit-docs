# RelatedDocument

A project document: an uploaded file, or a link when there is no file.

## Definition

- **Type:** Class
- **Namespace:** `marketing.models`
- **Bases:** `models.Model`

```python
class RelatedDocument
```

## Remarks

Its kind (`doc_type`) is read from the file's extension, or is a link; a
stored kind could say "pdf" for a spreadsheet and nothing checked it.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [created_at](attributes/created_at.md) | - |
| [doc_type](attributes/doc_type.md) | - |
| [DOC_TYPES](attributes/DOC_TYPES.md) | - |
| [file](attributes/file.md) | - |
| [file_extension](attributes/file_extension.md) | - |
| [file_name](attributes/file_name.md) | - |
| [flow_step](attributes/flow_step.md) | - |
| [project](attributes/project.md) | - |
| [summary](attributes/summary.md) | - |
| [title](attributes/title.md) | - |
| [updated_at](attributes/updated_at.md) | - |
| [url_link](attributes/url_link.md) | - |

## Methods

| Method | Description |
| :--- | :--- |
| [get_doc_type_display](methods/get_doc_type_display.md) | - |
