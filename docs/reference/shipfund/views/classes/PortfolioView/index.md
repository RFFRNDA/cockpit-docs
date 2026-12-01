# PortfolioView

Portofolio satu investor: penempatan dananya, jadwal, dan yang diterima.

## Definition

- **Type:** Class
- **Namespace:** `shipfund.views`
- **Bases:** `ButuhInvestor`, `TemplateView`

```python
class PortfolioView
```

## Remarks

Dijaga `ButuhInvestor`, dan sebelumnya tidak. Isinya nominal dan jadwal
penerimaan satu orang, sementara `investor_saat_ini` dulu jatuh ke investor
pertama di database untuk siapa pun yang tidak punya profil -- jadi seorang
surveyor yang membuka halaman ini membaca portofolio orang lain, lengkap.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [template_name](attributes/template_name.md) | Path template HTML 'shipfund/portfolio.html' untuk halaman portofolio investor. |

## Methods

| Method | Description |
| :--- | :--- |
| [get_context_data](methods/get_context_data.md) | Menyiapkan konteks portofolio berisi daftar order, total dana ditempatkan dan dikembalikan, form rekening tujuan, dokumen KYC, serta jadwal pembayaran dan ringkasan penerimaan investor. |
