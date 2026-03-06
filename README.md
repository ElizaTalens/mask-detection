
# Deteksi Pemakaian Masker (Mask Detection) 😷

Selamat datang di proyek **Deteksi Pemakaian Masker**. Proyek ini merupakan implementasi Machine Learning dan Computer Vision untuk mendeteksi apakah seseorang menggunakan masker atau tidak di dalam sebuah gambar atau video. Model dilatih menggunakan dataset gambar yang telah dianotasi dengan format YOLO.

## 🌟 Fitur Utama
* **Deteksi Otomatis:** Mampu mendeteksi wajah dalam gambar dan mengklasifikasikannya ke dalam kategori penggunaan masker (misal: *With Mask*, *Without Mask*, dll).
* **Dataset Terstruktur:** Dilengkapi dengan dataset siap pakai yang dibagi menjadi set pelatihan (`train`) dan pengujian (`test`), lengkap dengan gambar dan label bounding box (format `.txt`).
* **Pipeline End-to-End:** Disediakan Jupyter Notebook (`DeteksiPemakaianMasker.ipynb`) yang mencakup proses eksplorasi data, pelatihan model (training), hingga pengujian (inference).

## 🛠️ Teknologi yang Digunakan
Proyek ini dibangun menggunakan teknologi dan library berikut:
* **Bahasa Pemrograman:** Python 3.x
* **Environment:** Jupyter Notebook / Google Colab
* **Deep Learning Framework:** PyTorch & Arsitektur YOLO (You Only Look Once)
* **Computer Vision:** OpenCV
* **Data Processing & Visualisasi:** Pandas, Matplotlib, NumPy

## 📋 Prasyarat Instalasi
Sebelum menjalankan proyek ini di mesin lokal Anda, pastikan Anda telah menginstal beberapa prasyarat berikut:

1.  **Python 3.8** atau lebih baru.
2.  **Git** untuk melakukan cloning repository.
3.  Disarankan menggunakan **Virtual Environment** (seperti `venv` atau `conda`).

Library dasar yang perlu diinstal (bisa disesuaikan dengan versi YOLO yang dipakai di dalam notebook):
```bash
pip install jupyter notebook torch torchvision torchaudio opencv-python matplotlib pandas pyyaml ultralytics

```

## 📁 Susunan Project

Struktur folder dan file dalam repositori ini adalah sebagai berikut:

```text
mask-detection/
├── DeteksiPemakaianMasker.ipynb    # Jupyter Notebook utama berisi kode untuk training dan testing
├── README.dataset.txt              # Informasi mengenai asal-usul dataset
├── data.yaml                       # File konfigurasi dataset (mendefinisikan jumlah class dan path folder data)
└── dataset.zip/                    # Arsip dataset (jika belum diekstrak)
    └── dataset/
        ├── train/                  # Data pelatihan (Training set)
        │   ├── images/             # Gambar untuk training (.jpg)
        │   └── labels/             # Label anotasi format YOLO (.txt)
        └── test/                   # Data pengujian (Testing set)
            ├── images/             # Gambar untuk testing (.jpg)
            └── labels/             # Label anotasi format YOLO (.txt)

```

## 🚀 Contoh Penggunaan

**Langkah 1: Clone Repositori**

```bash
git clone [https://github.com/username/mask-detection.git](https://github.com/username/mask-detection.git)
cd mask-detection

```

**Langkah 2: Ekstrak Dataset (Jika diperlukan)**
Pastikan folder `dataset/` hasil ekstraksi dari `dataset.zip` berada pada direktori yang sama dengan notebook, atau sesuaikan path di dalam file `data.yaml`.

**Langkah 3: Jalankan Jupyter Notebook**
Buka terminal dan ketikkan perintah berikut:

```bash
jupyter notebook

```

Buka file `DeteksiPemakaianMasker.ipynb`.

**Langkah 4: Training & Inference**
Ikuti instruksi dan jalankan sel (cells) secara berurutan di dalam Jupyter Notebook untuk memulai proses instalasi dependensi spesifik, memuat dataset (`data.yaml`), melatih model deteksi objek, dan melakukan inferensi pada gambar tes untuk melihat hasil deteksi masker.

## 🤝 Kontribusi

Kami sangat menyambut kontribusi dari siapa saja! Jika Anda ingin menambahkan fitur, memperbaiki bug, atau meningkatkan kualitas dokumentasi, silakan ikuti langkah-langkah berikut:

1. **Fork** repositori ini.
2. Buat branch fitur Anda (`git checkout -b fitur/FiturBaruAnda`).
3. Lakukan **Commit** pada perubahan Anda (`git commit -m 'Menambahkan fitur deteksi masker ganda'`).
4. **Push** ke branch tersebut (`git push origin fitur/FiturBaruAnda`).
5. Buka **Pull Request** (PR) di repositori asli.


```
