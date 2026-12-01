# Attributes (WorkflowCondition)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [error_message](error_message.md) | - | CharField pesan kesalahan yang ditampilkan apabila ekspresi kondisi tidak terpenuhi. |
| [expression](expression.md) | - | CharField ekspresi kondisi yang dievaluasi pada transisi workflow. |
| [transition](transition.md) | - | ForeignKey (`CASCADE`) ke `WorkflowTransition` pemilik syarat kondisi ini. |
