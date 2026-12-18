# Project Pengantar Sains Data – Kelompok F
## Deskripsi Proyek
Proyek ini dilakukan untuk menerapkan metode klasifikasi dalam mengidentifikasi keaslian uang kertas berdasarkan karakteristik citra uang kertas. Dataset yang digunakan adalah Banknote Authentication Dataset dari UCI Machine Learning Repository.

Penelitian ini membandingkan dua algoritma klasifikasi, yaitu:
1. Logistic Regression
2. K-Nearest Neighbors (KNN)

Performa kedua algoritma dievaluasi menggunakan accuracy, precision, recall, dan F1-score.

## Dataset
Dataset yang digunakan adalah Banknote Authentication Dataset dengan empat variabel prediktor:
- Variance
- Skewness
- Curtosis
- Entropy

Variabel target:
- Class 0: Uang asli
- Class 1: Uang palsu

Sumber dataset: [UCI Machine Learning Repository – Banknote Authentication](https://archive.ics.uci.edu/dataset/267/banknote+authentication)

## Metode
Tahapan pengerjaan proyek meliputi:
1. Memahami dataset.
2. Melakukan eksplorasi dan preprocessing data.
3. Membagi data menjadi data latih dan data uji dengan proporsi 80:20.
4. Melakukan standardisasi data.
5. Membangun model Logistic Regression dan KNN.
6. Mengevaluasi dan membandingkan performa kedua model.

## Struktur Repository
Project-PSD_Kelompok-F/
│
├── Dataset/
│   └── banknote_authentication.csv
│
├── Laporan Akhir/
│   └── Laporan_Project_PSD_Kelompok_F.pdf
│
├── Slide Presentasi/
│   └── Presentasi_Project_PSD_Kelompok_F.pdf
│
├── ipynb/
│   └── Project_Pengantar_Sains_Data.ipynb
│
└── README.md

## Anggota Kelompok
1. [Naufal Luqyana Athollah  – [K1D025086]
2. [Elhan Della Yolanda  ] – [K1D025090]
3. [Nadien Dwi Anggraini ] – [K1D025098]
4. [Denilson Dwi Putra Tinambunan ] – [K1D025110]
5. [Fina Zahroh] – [K1D025112]

## Tools dan Library
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
