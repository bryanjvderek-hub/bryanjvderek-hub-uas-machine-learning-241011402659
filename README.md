# UAS Machine Learning

**Nama:** Bryan Justin Valentino Derek  
**NIM:** 241011402659  
**Kelas:** Belum diinformasikan  
**random_state:** 59

## Ringkasan pengerjaan
Notebook `tugas_UAS.ipynb` telah diisi untuk seluruh Bagian A, B, C, D, dan Bonus, lalu dijalankan dengan seluruh sel berhasil tanpa error.

- **Bagian A – K-Means pelanggan kedai kopi:** K terpilih = 4 berdasarkan silhouette tertinggi (sekitar 0,633).
- **Bagian B – PCA + K-Means smartphone:** 3 komponen diperlukan untuk menjelaskan minimal 80% variansi; dua komponen menjelaskan sekitar 78,95%. K pada ruang PCA = 4 berdasarkan silhouette.
- **Bagian C – Q-Learning:** agent dilatih selama 500 episode dengan reward lumpur -10. Policy hasil training menemukan jalur menuju goal tanpa melewati lumpur (10 langkah, total reward 11).
- **Bagian D:** lima pertanyaan konsep dijawab.
- **Bonus:** dilakukan perbandingan dengan scikit-learn untuk scaling, K-Means, silhouette, PCA, explained variance, loading, dan pembagian cluster.

## Isi repositori
- `tugas_UAS.ipynb` — notebook UAS yang sudah dijalankan dan berisi output/grafik.
- `Kopi_Data.csv` — dataset pelanggan kedai kopi.
- `Smartphone_Data.csv` — dataset spesifikasi smartphone.
- `Maze_Map.csv` — peta labirin Q-Learning.

## Cara menjalankan
Buka notebook menggunakan Jupyter Notebook / JupyterLab / Google Colab. Pastikan tiga file CSV berada satu folder dengan notebook. Library utama: `numpy`, `pandas`, `matplotlib`; bagian bonus menggunakan `scikit-learn`.

## Catatan
Kolom kelas pada identitas belum diisi karena kelas Reg B atau Reg C belum dikonfirmasi. Pastikan kelas ditambahkan sebelum pengumpulan. Buat repositori GitHub publik bernama `uas-machine-learning-241011402659`, unggah empat file di atas, lalu kumpulkan tautan repositori di Mentari.
