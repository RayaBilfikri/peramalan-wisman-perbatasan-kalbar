# Peramalan Kunjungan Wisatawan Mancanegara di Perbatasan Darat Kalimantan Barat

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/RayaBilfikri/peramalan-wisman-perbatasan-kalbar/blob/main/notebooks/01_Peramalan_Wisman_Perbatasan_Kalbar.ipynb)

Repositori ini berisi data, kode, dan hasil untuk artikel:

> M. R. Bilfikri, M. Roihan, and M. F. Ramadhan, "Peramalan Kunjungan Wisatawan Mancanegara di Perbatasan Darat Kalimantan Barat," *Journal of Applied Informatics and Computing (JAIC)*, 2027 (dalam proses penelaahan).

Penelitian ini membandingkan naif musiman, Holt-Winters, SARIMA dengan intervensi pemulihan, SARIMAX dengan kurs MYR/IDR serta dummy Idulfitri dan Imlek, dan XGBoost untuk meramal kunjungan wisman bulanan melalui PLBN Entikong, Aruk, dan Nanga Badau. Model dievaluasi dengan skema *rolling-origin* (45 titik asal, horizon 1–12 bulan), uji Diebold–Mariano, dan interval prediksi empiris.

Program Studi Sistem Informasi, FMIPA, Universitas Tanjungpura.

## Isi repositori

| Folder / file | Isi |
|---|---|
| `data/dataset_final_adw.csv` | Dataset analisis: 117 bulan (Januari 2017 – September 2026) |
| `data/kunjungan_perbatasan_kalbar.csv` | Data mentah kunjungan wisman per PLBN dari BPS |
| `data/kurs_myr_bulanan.csv` | Rata-rata bulanan kurs tengah MYR/IDR |
| `data/kurs_transaksi_myr_bi.xlsx` | Data kurs harian asli dari Bank Indonesia |
| `notebooks/00_Pembentukan_Dataset.ipynb` | Penyusunan dataset dari data mentah |
| `notebooks/01_Peramalan_Wisman_Perbatasan_Kalbar.ipynb` | Analisis lengkap lima tahap, beserta keluarannya |
| `results/` | Hasil evaluasi *rolling-origin*, koefisien SARIMAX, dan ramalan akhir |
| `figures/` | Gambar 1–4 pada artikel |

## Sumber data

- Badan Pusat Statistik, *Jumlah Kunjungan Wisatawan Mancanegara per Bulan ke Indonesia Menurut Pintu Masuk*, https://www.bps.go.id
- Bank Indonesia, *Kurs Transaksi Bank Indonesia*, https://www.bi.go.id/id/statistik/informasi-kurs/transaksi-bi/default.aspx

## Cara menjalankan

**Google Colab.** Klik tombol *Open in Colab* di atas, lalu pilih *Runtime → Run all*. Data dibaca langsung dari repositori ini. Evaluasi *rolling-origin* memerlukan waktu beberapa menit.

**Komputer lokal.**

```
git clone https://github.com/RayaBilfikri/peramalan-wisman-perbatasan-kalbar.git
cd peramalan-wisman-perbatasan-kalbar
pip install -r requirements.txt
jupyter notebook notebooks/01_Peramalan_Wisman_Perbatasan_Kalbar.ipynb
```

`notebooks/00_Pembentukan_Dataset.ipynb` dijalankan dari folder utama repositori dan menghasilkan `data/dataset_final.csv`, yang isinya sama dengan `data/dataset_final_adw.csv`.

## Lisensi

Kode dirilis dengan lisensi MIT. Data mentah tetap mengikuti ketentuan BPS dan Bank Indonesia sebagai sumbernya.
