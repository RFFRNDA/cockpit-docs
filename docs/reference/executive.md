# executive

## `executive.views`

The executive agents' page, read top to bottom as a problem climbs: what waits on the Director Agent, what the
General Manager Agent chases, what each division Manajer reported to it, and the Corporate Secretary to ask.

Both agents run in agent-monitoring once a morning (its app `cockpit_executive`), and their readings are pulled like
every agent's (`agent_insight.handoff`): one row a day each, under `AgentInsight.TARGET_ALL`. Verdicts, ranking
(nearest impact date first) and options are the agents'. Here they are only counted (the tiles) and dated against
today. Each row is linked and read now by the module that found it (`agent_insight.escalations.rows_linked`), so it
says what that module's card says of it, and a link the reader would be refused at is greyed with the reason.

Each row is listed once, at the highest level it reached: a row forwarded to the Director is not listed again under
the General Manager. The Director's risks are not listed: agent-monitoring builds them (`director.py` `risks`) from the
General Manager's nearest rows and its poor Manajers, which the page lists already, nearest first and worst first.
A row has one drawer (design 20 section 4), addressed by its identity, and every Manajer has one; each holds the whole
row and the agent readings it comes from. The checker's objections are left out, as on the Manajer cards
(`pinishi.agent_cards.ManagerDivision.manager_card`).

### Ringkasan Modul

| Function | Ringkasan |
| :--- | :--- |
| `board` | The two readings and the Corporate Secretary's card, each left out while the lead hides it from everyone. |

| Attribute | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `AVATAR` | - | - |
| `BOD` | - | - |
| `KIND_ICON` | - | - |
| `ROLES` | - | - |
| `STALE` | - | - |
| `STALE_DAYS` | - | - |
| `UNDATED` | - | - |
| `WORST_FIRST` | - | - |

### `executive.views.board`

```python
def executive.views.board(request)
```

The two readings and the Corporate Secretary's card, each left out while the lead hides it from everyone.
