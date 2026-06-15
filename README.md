# Operasi Dasar pada Sinyal dan Citra

## Nama Mahasiswa
- Nama          : ZAHRA ARAYANINDRA ARUM SAMUDRA
- NIM           : 452024618068
- Program Studi : Teknik Informatika

## Deskripsi Singkat Project
Project ini bertujuan untuk mempelajari dan mengimplementasikan operasi dasar pada sinyal 1D dan citra 2D menggunakan bahasa pemrograman Python pada platform Google Colab. Operasi yang dilakukan meliputi penjumlahan, penggeseran (shift), amplifikasi, serta pengujian sifat sistem linier melalui homogenitas dan additivitas.

Melalui eksperimen ini, dilakukan analisis terhadap perubahan yang terjadi pada sinyal dan citra setelah diberikan berbagai operasi dasar. Hasil eksperimen digunakan untuk memahami konsep dasar Pengolahan Sinyal Digital serta penerapannya dalam pengolahan data digital.

## Library yang Digunakan
- NumPy
- Matplotlib
- OpenCV (cv2)
- Google Colab

## Cara Menjalankan Notebook
1. Buka Google Colab.
2. Upload file notebook `operasi_sinyal_citra.ipynb`.
3. Jalankan setiap cell secara berurutan menggunakan tombol **Run** atau **Shift + Enter**.
4. Upload citra yang digunakan saat diminta oleh program.
5. Amati hasil visualisasi sinyal, citra, dan pengujian sistem linier yang ditampilkan.
6. Bandingkan hasil setiap operasi dan lakukan analisis sesuai tujuan eksperimen.

## Struktur Folder Project

Operasi_Dasar_Sinyal_Citra/

│

├── operasi_sinyal_citra.ipynb

├── Laporan_Tugas Eksperimen Operasi Dasar pada Sinyal_Zahra Araya_452024618068_C1.pdf

├── README.md

└── requirements.txt

## Ringkasan Hasil Eksperimen

### Operasi pada Sinyal 1D
- Sinyal diskrit berhasil dibuat menggunakan fungsi sinus dan unit step.
- Operasi penjumlahan menghasilkan sinyal baru yang merupakan kombinasi dua sinyal masukan.
- Operasi penggeseran mengubah posisi sinyal tanpa mengubah bentuk dasarnya.
- Operasi amplifikasi mengubah amplitudo sinyal sesuai nilai faktor pengali (α).

### Operasi pada Citra 2D
- Citra berhasil dibaca dan ditampilkan menggunakan OpenCV.
- Operasi penjumlahan citra menghasilkan citra baru dengan tingkat intensitas yang lebih tinggi.
- Operasi penggeseran (translasi) memindahkan posisi objek pada citra.
- Operasi amplifikasi memengaruhi tingkat kecerahan citra sesuai nilai α yang diberikan.

### Uji Sistem Linier
- Sistem T(x)=2x memenuhi sifat homogenitas dan additivitas sehingga termasuk sistem linier.
- Sistem T(x)=x² tidak memenuhi sifat homogenitas sehingga termasuk sistem non-linier.
- Hasil pengujian menunjukkan bahwa sistem linier lebih mudah dianalisis dan diprediksi dibandingkan sistem non-linier.

### Studi Kasus
- Operasi amplifikasi citra dapat digunakan untuk meningkatkan tingkat kecerahan (brightness).
- Nilai faktor pengali yang terlalu besar dapat menyebabkan hilangnya detail pada bagian citra tertentu.
- Operasi dasar pada citra memiliki banyak penerapan dalam pengolahan foto digital dan computer vision.

## Kesimpulan Singkat

Berdasarkan hasil eksperimen, operasi dasar pada sinyal 1D dan citra 2D seperti penjumlahan, penggeseran, dan amplifikasi dapat diimplementasikan dengan baik menggunakan Python. Pengujian sistem linier menunjukkan bahwa suatu sistem harus memenuhi sifat homogenitas dan additivitas agar dapat dikategorikan sebagai sistem linier.

Eksperimen ini membantu memahami konsep dasar Pengolahan Sinyal Digital serta menunjukkan bahwa operasi-operasi sederhana memiliki peran penting dalam berbagai aplikasi nyata seperti pengolahan citra, multimedia, dan sistem komunikasi digital.
