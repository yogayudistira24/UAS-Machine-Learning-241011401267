# UAS Machine Learning: K-Means, PCA, dan Q-Learning

| | |
|---|---|
| **Nama** | Yoga Yudistira |
| **NIM** | 241011401267 |
| **Kelas** | 05TPLM003 |
| **random_state** | 67 (2 digit terakhir NIM) |

Semua model dan metrik diimplementasikan dengan NumPy. `scikit-learn` hanya dipakai pada soal bonus sebagai pembanding.

## Isi repositori

| File | Keterangan |
|---|---|
| `tugas_UAS.ipynb` | Notebook jawaban, sudah dijalankan lengkap dengan output |
| `Kopi_Data.csv` | Data pelanggan kedai kopi (120 baris) |
| `Smartphone_Data.csv` | Data spesifikasi smartphone (120 baris) |
| `Maze_Map.csv` | Peta labirin 7 x 9 |

## Ringkasan hasil

### Bagian A: K-Means (pelanggan kedai kopi)

- **K terpilih: 4** (elbow dan silhouette sepakat), inertia 23,69, silhouette **0,6325**

| Cluster | Segmen | Rata-rata kunjungan/bulan | Rata-rata belanja (ribu Rp) | Jumlah |
|---|---|---|---|---|
| 0 | Reguler menengah | 13,87 | 75,81 | 31 |
| 1 | Pembelanja besar | 10,33 | 121,79 | 24 |
| 2 | Harian hemat | 21,80 | 27,91 | 35 |
| 3 | Pengunjung jarang | 4,47 | 47,37 | 30 |

### Bagian B: PCA + K-Means (smartphone)

- **Explained variance:** PC1 44,52% + PC2 34,43% = **78,95%** (3 komponen untuk minimal 80%)
- **PC1** = kelas spesifikasi dan harga, **PC2** = ukuran fisik dan baterai
- **K terpilih: 4**, silhouette di ruang PCA **0,7091**
- **Segmen:** Flagship (27), Mid-range ringkas (33), Performa baterai besar (30), Entry-level (30)
- Hanya 3 dari 120 smartphone (2,5%) dikelompokkan berbeda dibandingkan model tanpa PCA

### Bagian C: Q-Learning (labirin dengan lumpur)

- **Jalur yang dipelajari:** (0,0) → (1,0) → (2,0) → (2,1) → (2,2) → (3,2) → (4,2) → (4,1) → (4,0) → (5,0) → (6,0)
- **10 langkah, total reward 11**, tidak melewati lumpur (jalur lewat lumpur: 8 langkah, total reward 4)
- Rata-rata reward 50 episode pertama -50,22, 50 episode terakhir 9,60
- Titik impas reward lumpur: **-3** (total reward biasa) atau sekitar -4,74 (reward terdiskon, gamma 0,9)

### Bonus: perbandingan dengan scikit-learn

- Data kopi: inertia, silhouette, dan pembagian cluster identik
- Data smartphone: explained variance dan loading identik, 1 dari 120 data berbeda cluster karena inisialisasi centroid

## Cara menjalankan

```bash
pip install numpy pandas matplotlib scikit-learn notebook
jupyter notebook tugas_UAS.ipynb
```

Pilih **Run All**. Pastikan ketiga file CSV berada di folder yang sama dengan notebook.
