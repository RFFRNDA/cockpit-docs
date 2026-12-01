# delete_workflow_node

Endpoint POST JSON untuk menghapus satu `WorkflowNode` beserta tugasnya sambil mengosongkan referensi pada `CostItem` dan `EVMSnapshot`.

## Definition

- **Type:** Function
- **Namespace:** `project_finance.views`

```python
def delete_workflow_node(request, cost_item_id, node_id)
```

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |
| `cost_item_id` | - | - |
| `node_id` | - | - |
