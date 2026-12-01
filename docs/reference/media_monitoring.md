# media_monitoring

## `media_monitoring.views`

### Ringkasan Modul

| Function | Ringkasan |
| :--- | :--- |
| `ai_status` | What the viewer can do about cards that are not ready; None when every card is. |
| `dashboard` | - |
| `docx` | - |
| `generate` | Ask agent_news to draft the cards of one tab for a custom range or keywords. |
| `negative_news` | {state, kind, items} from the `_news_params` read: state is 'ready', 'empty' or 'unavailable' (also when |
| `pdf` | - |
| `xlsx` | - |

| Attribute | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `APP` | - | - |
| `DOCX_TYPE` | - | - |
| `NEWS_POOL` | - | - |
| `SUMMARY_CHARS` | - | - |
| `logger` | - | - |

### `media_monitoring.views.ai_status`

```python
def media_monitoring.views.ai_status(f, tab, answers, combo) -> dict | None
```

What the viewer can do about cards that are not ready; None when every card is.

### `media_monitoring.views.dashboard`

```python
def media_monitoring.views.dashboard(request)
```

### `media_monitoring.views.docx`

```python
def media_monitoring.views.docx(request)
```

### `media_monitoring.views.generate`

```python
def media_monitoring.views.generate(request)
```

Ask agent_news to draft the cards of one tab for a custom range or keywords.

It writes nothing in the cockpit database, so the read role is enough on purpose.

### `media_monitoring.views.negative_news`

```python
def media_monitoring.views.negative_news(answer, summary_chars: int | None = SUMMARY_CHARS) -> dict
```

{state, kind, items} from the `_news_params` read: state is 'ready', 'empty' or 'unavailable' (also when
agent_news is not configured). The PDF passes None to keep each summary whole.

### `media_monitoring.views.pdf`

```python
def media_monitoring.views.pdf(request)
```

### `media_monitoring.views.xlsx`

```python
def media_monitoring.views.xlsx(request)
```
