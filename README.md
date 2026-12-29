# Analisis Pick Rate Agent di Valorant Champions 2024 Seoul

Final Project (EAS) Aljabar Linier 2026.

## Anggota Kelompok

| Nama | NRP |
|---|---|
| Philio Manuel Setiawan | 5053261006 |
| Fahri Achmad Muzaqie | 5053261012 |
| Muhammad Azizi | 5053261040 |

## Tentang Proyek

Proyek ini menganalisis seberapa sering tiap agent dipilih di Valorant Champions 2024. Data disaring, dibersihkan, diurutkan, lalu ditampilkan dalam grafik batang. Analisisnya bersifat deskriptif, tanpa model prediksi.

## Dataset

[Valorant Champion Tour Data (Kaggle, ryanluong1)](https://www.kaggle.com/datasets/ryanluong1/valorant-champion-tour-2021-2023-data)

File yang dipakai: `agents_pick_rates.csv` dari folder data 2024.

## Struktur Folder

```
├── README.md
├── dataset/
│   └── agents_pick_rates.csv
└── notebook/
    └── valorant-champions-2024-seoul-agent-pick-rates.ipynb
```

## Cara Menjalankan

1. Clone atau download repository ini.
2. Install library yang dibutuhkan:
   ```
   pip install pandas matplotlib seaborn scikit-learn notebook
   ```
3. Buka notebook:
   ```
   cd notebook
   jupyter notebook valorant-champions-2024-seoul-agent-pick-rates.ipynb
   ```
4. Jalankan semua cell secara berurutan (**Run All**).

## Hasil Utama (Semua Map)

| Agent | Pick Rate |
|---|---|
| Omen | 62% |
| Sova | 52% |
| Viper | 50% |

Reyna memiliki pick rate 0%.

Pick rate menunjukkan seberapa sering agent dipilih, bukan seberapa kuat agent tersebut.
