# Attributes (EVMSnapshot)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [actual_cost](actual_cost.md) | - | DecimalField opsional biaya aktual kumulatif (AC) hingga `snapshot_date`. |
| [actual_milestone](actual_milestone.md) | - | ForeignKey opsional (`SET_NULL`) ke `WorkflowNode` milestone aktual yang dicapai pada tanggal snapshot. |
| [cost_item](cost_item.md) | - | ForeignKey (`CASCADE`) ke `CostItem` pemilik snapshot EVM ini. |
| [earned_value](earned_value.md) | - | DecimalField opsional nilai hasil (EV) kumulatif hingga `snapshot_date`. |
| [milestone_status](milestone_status.md) | - | Property yang membandingkan urutan `actual_milestone` terhadap `planned_milestone` menjadi `'ON_TRACK'`, `'AHEAD'`, atau `'BEHIND'`. |
| [planned_milestone](planned_milestone.md) | - | ForeignKey opsional (`SET_NULL`) ke `WorkflowNode` milestone rencana pada tanggal snapshot. |
| [planned_value](planned_value.md) | - | DecimalField nilai rencana (PV) kumulatif hingga `snapshot_date`. |
| [snapshot_date](snapshot_date.md) | - | DateField tanggal penanda periode pencatatan snapshot EVM. |
| [updated_by](updated_by.md) | - | ForeignKey opsional (`SET_NULL`) ke model user yang memperbarui snapshot. |
