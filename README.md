# Tugas Praktikum Pembelajaran Mesin

**Nama:** Muhammad Iqbal Junialdi  
**NIM:** A11.2024.15636  
**Prodi:** Teknik Informatika  
**Kampus:** Universitas Dian Nuswantoro (UDINUS)  
**Mata Kuliah:** Pembelajaran Mesin  
**Semester:** Genap 2025/2026

---

## Deskripsi

Repo ini berisi seluruh tugas praktikum mingguan mata kuliah Pembelajaran Mesin dari pertemuan 1 sampai 14. Setiap minggu ada satu file Jupyter Notebook yang berisi materi, eksplorasi kode, dan studi kasus.

Semua notebook ditulis dalam Bahasa Indonesia, menjalankan kode dari dasar (`from scratch`) sekaligus menggunakan library populer seperti Scikit-Learn dan TensorFlow/Keras.

---

## Daftar Isi

| Minggu | Topik | File |
|--------|-------|------|
| 1 | Pengenalan Machine Learning | [`Iqbal_Minggu1_Pengenalan_ML.ipynb`](Minggu-1/Iqbal_Minggu1_Pengenalan_ML.ipynb) |
| 2 | Akuisisi & Pembersihan Data | [`Iqbal_Minggu2_Akuisisi_Data.ipynb`](Minggu-2/Iqbal_Minggu2_Akuisisi_Data.ipynb) |
| 3 | Analisis Data Eksploratif (EDA) | [`Iqbal_Minggu3_EDA.ipynb`](Minggu-3/Iqbal_Minggu3_EDA.ipynb) |
| 4 | Persiapan Data & Evaluasi Model | [`Iqbal_Minggu4_Persiapan_Data.ipynb`](Minggu-4/Iqbal_Minggu4_Persiapan_Data.ipynb) |
| 5-6 | Klasifikasi: KNN, Naive Bayes, Decision Tree | [`Iqbal_Minggu5_6_Klasifikasi.ipynb`](Minggu-5-6/Iqbal_Minggu5_6_Klasifikasi.ipynb) |
| 7 | Jaringan Saraf Tiruan (ANN) | [`Iqbal_Minggu7_JST.ipynb`](Minggu-7/Iqbal_Minggu7_JST.ipynb) |
| 8-9-10 | CNN, Augmentasi Data, Transfer Learning | [`Iqbal_Minggu8_9_10_CNN_TransferLearning.ipynb`](Minggu-8-9-10/Iqbal_Minggu8_9_10_CNN_TransferLearning.ipynb) |
| 11-12 | Regresi Linear Sederhana & Ganda | [`Iqbal_Minggu11_12_Regresi.ipynb`](Minggu-11-12/Iqbal_Minggu11_12_Regresi.ipynb) |
| 13-14 | Clustering: K-Means & AHC | [`Iqbal_Minggu13_14_Clustering.ipynb`](Minggu-13-14/Iqbal_Minggu13_14_Clustering.ipynb) |

---

## Isi Setiap Minggu

### Minggu 1 -- Pengenalan ML
Definisi machine learning, tiga cabang utama (supervised, unsupervised, reinforcement), perbedaan dengan pemrograman tradisional, dan demo klasifikasi dataset Iris pakai KNN, Decision Tree, serta SVM.

### Minggu 2 -- Akuisisi & Pembersihan Data
Jenis-jenis data, cara membaca CSV/URL, penanganan missing values (mean/median/modus/SimpleImputer), encoding kategorikal (label/ordinal/one-hot), feature scaling (StandardScaler/MinMaxScaler/RobustScaler), serta deteksi dan penanganan outlier pakai metode IQR.

### Minggu 3 -- EDA
Statistik deskriptif, histogram, boxplot, heatmap korelasi (Pearson), uji ANOVA F-test dan Mutual Information untuk feature importance. Studi kasus pada dataset Wine dan Iris.

### Minggu 4 -- Persiapan Data & Evaluasi
Feature engineering (log transform, PCA), penanganan data tidak seimbang pakai SMOTE, metrik evaluasi (accuracy, precision, recall, F1, ROC-AUC), K-Fold Cross-Validation, dan analisis bias-variance tradeoff.

### Minggu 5-6 -- Klasifikasi
Implementasi tiga algoritma klasifikasi: K-Nearest Neighbors, Naive Bayes (Gaussian), dan Decision Tree. Termasuk tuning hyperparameter dan visualisasi decision boundary.

### Minggu 7 -- ANN
Perceptron sederhana dari nol pakai NumPy, MLP pakai Scikit-Learn, dan pembuatan model neural network pakai TensorFlow/Keras dengan early stopping dan kurva loss/accuracy.

### Minggu 8-9-10 -- CNN & Transfer Learning
Pembangunan arsitektur CNN untuk Fashion MNIST, augmentasi data pakai ImageDataGenerator (rotasi, flip, shift), dan transfer learning pakai MobileNetV2 (feature extraction + fine-tuning).

### Minggu 11-12 -- Regresi Linear
Simple Linear Regression dari nol, Multiple Linear Regression pakai California Housing, evaluasi pakai R-squared/MSE/MAE, analisis residual, polynomial regression, dan regularisasi Ridge & Lasso.

### Minggu 13-14 -- Clustering
K-Means dari nol dengan inisialisasi K-Means++, Elbow Method & Silhouette Score untuk menentukan jumlah klaster optimal, Agglomerative Hierarchical Clustering (AHC) dengan berbagai linkage, serta dendrogram.

---

## Cara Pakai

1. Clone repo ini:
   ```
   git clone https://github.com/norelac/project-mingguan-PM_A11.2024.15636.git
   ```
2. Buka folder yang diinginkan
3. Jalankan file `.ipynb` pakai Jupyter Notebook atau VS Code

### Dependensi

```
numpy
pandas
matplotlib
seaborn
scikit-learn
tensorflow
scipy
```

---

## Catatan

- Semua dataset yang dipakai bersifat built-in (bawaan Scikit-Learn) atau digenerate secara sintetis, jadi tidak perlu download file tambahan.
- Kode dan penjelasan ditulis sepenuhnya dalam Bahasa Indonesia.
- Setiap notebook berjalan mandiri (*self-contained*), bisa dijalankan satu per satu tanpa tergantung notebook lain.
