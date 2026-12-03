# Pengelolah-Citra-Digital
1. Deskripsi
Proyek ini merupakan eksperimen pengolahan citra digital untuk menganalisis pengaruh augmentasi citra terhadap konsistensi fitur warna dan tekstur serta kinerja klasifikasi motif batik Ceplok dan Nitik.
Eksperimen dilakukan menggunakan metode ekstraksi fitur warna dan tekstur, kemudian diklasifikasikan menggunakan algoritma Support Vector Machine (SVM) dengan kernel Radial Basis Function (RBF).
Tahapan penelitian meliputi:
Pengumpulan dataset citra batik Ceplok dan Nitik.
Prapemrosesan citra dengan mengubah ukuran menjadi 224 × 224 piksel.
Augmentasi citra menggunakan Rotation, Horizontal Flip, Brightness, dan Contrast.
Ekstraksi fitur warna menggunakan RGB dan HSV.
Ekstraksi fitur tekstur menggunakan GLCM dan LBP.
Klasifikasi menggunakan SVM-RBF.
Evaluasi menggunakan Stratified Group K-Fold Cross-Validation sebanyak 5 lipatan.
Dataset awal terdiri dari 288 citra asli, yaitu 48 citra Ceplok dan 240 citra Nitik. Augmentasi menghasilkan 192 citra tambahan dari kelas Ceplok sehingga total dataset menjadi 480 citra, dengan masing-masing kelas berjumlah 240 citra.

2. Struktur Folder
Struktur folder proyek yang digunakan:
klasifikasi-batik/
│
├── Eksperimen_Baruu.ipynb
├── README.md
│
├── datasets/
│   ├── Ceplok/
│   │   ├── citra_ceplok_01.jpg
│   │   ├── citra_ceplok_02.jpg
│   │   └── ...
│   │
│   └── Nitik/
│       ├── citra_nitik_01.jpg
│       ├── citra_nitik_02.jpg
│       └── ...
│
└── hasil_eksperimen/

3. Cara Menjalankan
A. Persiapan
Pastikan Python dan pip sudah terinstal pada komputer.
Buka terminal atau Command Prompt, kemudian masuk ke direktori proyek.
B. Instalasi Dependensi
Jalankan perintah berikut:
python -m pip install --upgrade pip
Kemudian instal seluruh library yang diperlukan:
python -m pip install opencv-python numpy pandas matplotlib seaborn tqdm scikit-image scikit-learn jupyter
C. Menyiapkan Dataset
Pastikan dataset sudah ditempatkan sesuai struktur berikut:
datasets/
├── Ceplok/
│   └── 48 citra asli Ceplok
│
└── Nitik/
    └── 240 citra asli Nitik
Program membaca dataset dari direktori ./datasets.
D. Menjalankan Jupyter Notebook
Pada terminal, jalankan:
jupyter notebook
Setelah Jupyter terbuka:
Buka file Eksperimen_Baruu.ipynb.
Pastikan dataset sudah berada di folder datasets.
Jalankan seluruh cell secara berurutan menggunakan menu Run All.
Tunggu hingga proses augmentasi, ekstraksi fitur, klasifikasi, dan evaluasi selesai.
Periksa folder hasil_eksperimen untuk melihat hasil eksperimen.
E. Menjalankan Melalui Visual Studio Code
Buka folder proyek menggunakan Visual Studio Code.
Pastikan ekstensi Python dan Jupyter sudah terinstal.
Pilih Python Interpreter yang sudah memiliki seluruh dependensi.
Buka file Eksperimen_Baruu.ipynb.
Jalankan seluruh cell secara berurutan.
F. Mengatasi Kesalahan
Folder dataset tidak ditemukan: Periksa apakah folder datasets berada sejajar dengan notebook.
Jumlah dataset tidak sesuai: Pastikan terdapat 48 citra Ceplok dan 240 citra Nitik.
ModuleNotFoundError: Instal kembali library yang belum tersedia pada Python Interpreter yang digunakan.
Jupyter tidak dikenali: Pastikan Jupyter sudah terinstal dan coba jalankan python -m notebook.

4. Depedensi
Berikut library yang digunakan dalam proyek ini:
Library dan Fungsi
Python: Bahasa pemrograman utama.
OpenCV (opencv-python): Membaca, mengubah ukuran, mengonversi warna, dan melakukan augmentasi citra.
NumPy: Operasi numerik dan pengolahan array citra.
Pandas: Mengelola dataset, tabel fitur, dan hasil evaluasi.
Matplotlib: Membuat visualisasi citra dan grafik.
Seaborn: Membuat visualisasi confusion matrix.
tqdm: Menampilkan progress bar saat proses ekstraksi fitur.
scikit-image: Ekstraksi fitur GLCM dan Local Binary Pattern (LBP).
scikit-learn: StandardScaler, SVM, StratifiedGroupKFold, pipeline, dan evaluasi klasifikasi.
Jupyter Notebook: Menjalankan file eksperimen .ipynb.
Instalasi Seluruh Dependensi: Gunakan perintah berikut untuk menginstal seluruh library sekaligus:
python -m pip install opencv-python numpy pandas matplotlib seaborn tqdm scikit-image scikit-learn jupyter
Pemeriksaan Versi Library: Untuk melihat versi library yang sudah terinstal:
python -m pip show opencv-python numpy pandas matplotlib seaborn tqdm scikit-image scikit-learn jupyter
Ringkasan
Proyek ini membandingkan fitur warna RGB dan HSV serta fitur tekstur GLCM dan LBP untuk klasifikasi motif batik Ceplok dan Nitik menggunakan SVM-RBF. Seluruh proses dilakukan melalui Jupyter Notebook, mulai dari pengumpulan dataset, prapemrosesan, augmentasi, ekstraksi fitur, validasi silang, hingga evaluasi klasifikasi. Hasil eksperimen disimpan secara otomatis pada folder hasil_eksperimen.  
