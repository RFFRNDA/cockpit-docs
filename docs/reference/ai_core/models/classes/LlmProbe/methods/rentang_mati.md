# rentang_mati

Periode gangguan, diturunkan dari deretan baris `ok=False`.

## Definition

- **Type:** Method
- **Namespace:** `ai_core.models`
- **Class:** `LlmProbe`

```python
def rentang_mati(batas=20)
```

## Remarks

Kembaliannya daftar dict `{mulai, selesai, jumlah, jenis}`, terbaru
dulu. `selesai=None` berarti gangguannya masih berlangsung.

Dihitung di Python, bukan SQL: jumlah barisnya kecil (satu per
pemeriksaan) dan window function untuk mengelompokkan deretan berurutan
jauh lebih sulit dibaca daripada satu putaran biasa.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `batas` | - | `20` |
