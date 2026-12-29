# Apa yang Membuat Anggur Merah Berkualitas?

mohon maaf bu ralat pada link google collab di classroom, yang benar yang ini : https://colab.research.google.com/drive/11L-fip1TgdeZyqllk1VeiwXlkNA_cKaA?usp=sharing
Analisis aljabar linear pada 1.599 sampel anggur merah Vinho Verde, Portugal: matriks korelasi, regresi least squares (normal equation), VIF, PCA, SVD, dan Principal Component Regression (PCR). Perhitungan utama ditulis dengan NumPy.

## Anggota
| Nama | NRP |
|---|---|
| Moch Agung Nugraha | 5054261001 |
| Nairo Tammuz Yehuda Purba | 5054261032 |
| Orlando Fritz Sinambela | 5054261040 |

## Struktur
```
data/winequality-red.csv                  dataset (11 fitur + quality)
notebooks/red_wine_quality.ipynb          source code
slides/presentasi_kualitas_anggur_merah.pdf
requirements.txt
```

## Cara menjalankan
Butuh Python 3.12 atau lebih baru.
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook notebooks/red_wine_quality.ipynb
```
Lalu pilih **Run All**. Di Google Colab: buka notebook, unggah `winequality-red.csv` ke panel Files, lalu **Runtime > Run all**.

## Hasil utama
- Korelasi terkuat dengan quality: alcohol (+0,476) dan volatile acidity (−0,391).
- VIF di atas 5: fixed acidity (7,77) dan density (6,34).
- 7 komponen utama merangkum 90,83% variansi.
- OLS pada data uji: R² = 0,2875, RMSE = 0,657.
- PC1 saja belum layak jadi indeks kualitas (korelasi +0,110).

## Batasan
Hasil bersifat asosiatif. Data dibagi 80/20 menurut urutan baris, dan standardisasi memakai statistik seluruh data.

## Sumber data
P. Cortez, A. Cerdeira, F. Almeida, T. Matos, J. Reis (2009). Modeling wine preferences by data mining from physicochemical properties. *Decision Support Systems*, 47(4), 547–553.
