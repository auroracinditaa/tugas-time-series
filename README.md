# Peramalan Time Series: Produksi Utilitas Listrik & Gas AS

Tugas Individu Sains Manajemen: Peramalan *Time Series*.

## Dataset

- **Seri:** Industrial Production: Electric and Gas Utilities (NAICS 2211), Not Seasonally Adjusted (`IPG2211A2N`), indeks 2017 = 100, bulanan
- **Sumber:** Board of Governors of the Federal Reserve System (US), via FRED: https://fred.stlouisfed.org/series/IPG2211A2N
- **File:** `data/IPG2211A2N.csv` (snapshot diunduh 5 Desember 2026; FRED dapat merevisi data, jadi notebook memakai file ini)
- **Periode analisis:** Januari 2006 sampai Desember 2025 (240 observasi); data uji = 48 bulan terakhir (2022–2025)

## Isi repositori

| Berkas | Isi |
|---|---|
| `Laporan_NIM_Nama.pdf` | Laporan |
| `forecasting_listrik.ipynb` | Notebook lengkap (eksplorasi, metode klasik, SARIMA, MLP, LSTM, evaluasi) |
| `data/` | Dataset |
| `figures/` | Semua grafik yang dihasilkan notebook |
| `results/` | Semua tabel (CSV) yang dihasilkan notebook |
| `requirements.txt` | Versi paket Python |

## Menjalankan ulang

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute --inplace forecasting_listrik.ipynb
```

Model jaringan saraf memakai seed tetap (0, 1, 2) dan algoritme deterministik PyTorch di CPU, sehingga angka hasil run ulang sama.
