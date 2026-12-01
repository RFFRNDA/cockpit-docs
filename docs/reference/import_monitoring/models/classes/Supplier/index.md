# Supplier

Supplier Master Registry (Module 1).

## Definition

- **Type:** Class
- **Namespace:** `import_monitoring.models`
- **Bases:** `models.Model`

```python
class Supplier
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [code](attributes/code.md) | Kode identitas unik untuk supplier impor. |
| [country](attributes/country.md) | Negara asal perusahaan supplier. |
| [currency](attributes/currency.md) | Kode mata uang penagihan standar supplier dengan bawaan `'USD'`. |
| [email](attributes/email.md) | Alamat email kontak utama supplier. |
| [forwarder](attributes/forwarder.md) | Nama penyedia jasa forwarder logistik utama bagi supplier. |
| [inspection_type](attributes/inspection_type.md) | Jenis atau protokol inspeksi yang berlaku pada supplier. |
| [leadtime_port_to_port](attributes/leadtime_port_to_port.md) | Estimasi lead time pengiriman antar-pelabuhan dalam satuan hari. |
| [name](attributes/name.md) | Nama perusahaan supplier. |
| [port_name](attributes/port_name.md) | Nama pelabuhan keberangkatan standar milik supplier. |
| [remark](attributes/remark.md) | Catatan umum tambahan mengenai supplier. |
| [standard_incoterm](attributes/standard_incoterm.md) | Incoterm standar yang digunakan supplier dengan bawaan `'FOB'`. |
