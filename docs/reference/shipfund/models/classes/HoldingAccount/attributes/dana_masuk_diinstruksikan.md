# dana_masuk_diinstruksikan

Yang sudah diumumkan masuk tapi belum dikonfirmasi kustodian.

## Definition

- **Type:** Attribute
- **Namespace:** `shipfund.models`
- **Class:** `HoldingAccount`

## Remarks

Pasangan arah sebaliknya dari :attr:`dana_diinstruksikan`, dan
dipisahkan karena keduanya tidak pernah boleh saling menutup di satu
angka: yang belum datang tidak mengurangi janji yang sudah keluar, dan
janji yang keluar tidak membatalkan yang belum datang.
