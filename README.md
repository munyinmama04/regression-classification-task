## Deep-Learning-Task-Test
## regression-classification-task
 
# Tugas Machine Learning: Regresi & Klasifikasi

Repositori ini dikelola sebagai bagian dari tugas mata kuliah Machine Learning. Proyek ini mencakup implementasi Deep Learning menggunakan TensorFlow untuk menyelesaikan permasalahan regresi harga rumah dan klasifikasi multikelas pada data buah-buahan.

## Profil Mahasiswa
* **Nama:** [Haamid Ahmad Sargih]
* **NIM:** [201012520025]

## Cakupan Proyek

### 1. Regresi Linier (Minggu 3)
Menggunakan neural network untuk memprediksi harga perumahan di California berdasarkan data sensus tahun 1990.
* **Dataset:** `housing.csv` (California Housing Data)
* **Model:** Deep Neural Network (Sequential Model)
* **Framework:** TensorFlow & Keras

### 2. Klasifikasi Multikelas (Minggu 4)
Implementasi klasifikasi untuk menentukan kategori buah-buahan berdasarkan fitur yang tersedia.
* **Tipe Tugas:** Multiclass Classification (One-vs-All strategy)
* **Model:** Neural Network dengan Softmax activation

## Konfigurasi Eksperimen
Eksperimen ini dilakukan dengan parameter utama sebagai berikut:
* **Test Size:** 0.1 (Data testing sebesar 10%, sedangkan 90% digunakan untuk training).
* **Rasio Pembagian:** 9:1.
* **Alat:** Google Colaboratory (ipynb).

## Struktur Repositori
```text
.
├── README.md
├── Minggu 3 - Regresi Linier
│   ├── housing.csv
│   └── regression_with_tensorflow.ipynb
└── Minggu 4 - Klasifikasi
    └── colab_classification.ipynb