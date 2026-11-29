# Prediksi Kategori Kualitas Udara Hari Berikutnya Berdasarkan Riwayat Konsentrasi Polutan di DKI Jakarta Menggunakan Random Forest

## 1. Deskripsi
Project ini merupakan eksperimen Data Mining untuk memprediksi kategori Indeks Standar Pencemar Udara (ISPU) hari berikutnya di DKI Jakarta berdasarkan riwayat konsentrasi polutan. Algoritma Random Forest digunakan untuk membandingkan pengaruh panjang riwayat konsentrasi polutan selama 1 hari, 3 hari, dan 7 hari terhadap kinerja prediksi.

## 2. Sumber Dataset
Dataset yang digunakan merupakan data Indeks Standar Pencemar Udara (ISPU) di Provinsi DKI Jakarta yang diperoleh dari portal Satu Data Jakarta, dikelola oleh Dinas Lingkungan Hidup Provinsi DKI Jakarta.

**Sumber dataset:**  
https://satudata.jakarta.go.id/open-data/detail?kategori=dataset&page_url=data-indeks-standar-pencemar-udara-ispu-di-provinsi-dki-jakarta&data_no=1

Dataset mencakup data dari lima stasiun pemantauan kualitas udara di DKI Jakarta pada periode Januari 2024 hingga November 2025.

## 3. Cara Menjalankan
1. Clone repository ini atau unduh repository dalam format ZIP.
2. Pastikan dataset tersedia di folder `dataset/`.
3. Buka folder repository menggunakan VS Code atau buka notebook melalui Google Colab.
4. Buka file `notebook/project_data_mining.ipynb`.
5. Instal dependensi yang diperlukan sesuai bagian Dependensi.
6. Pastikan path dataset pada notebook sesuai dengan lokasi file dataset.
7. Jalankan seluruh cell notebook secara berurutan.

## 4. Dependensi
Library Python yang digunakan:

- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn (versi 1.9.1)
- Openpyxl

Instalasi dependensi:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn==1.9.1 openpyxl
```

