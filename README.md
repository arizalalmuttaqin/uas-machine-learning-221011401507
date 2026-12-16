# Tugas UAS Machine Learning

## Identitas Mahasiswa
* **Nama:** Arizal Almuttaqin
* **NIM:** 221011401507
* **Kelas:** Reg B
* **Mata Kuliah:** Machine Learning
* **Random State:** `7`

## Struktur Repositori

uas-machine-learning-221011401507/
├── README.md
├── tugas_UAS.ipynb
├── Kopi_Data.csv
├── Smartphone_Data.csv
└── Maze_Map.csv

## Ringkasan Hasil Pengerjaan

### Bagian A – K-Means Clustering (`Kopi_Data.csv`)

* **Jumlah Cluster Terpilih ($K$):** `4`
* **Inertia ($K = 4$):** `23.69` (`23.691007`)
* **Silhouette Score ($K = 4$):** `0.633` (`0.632517`)
* **Profil 4 Segmen Pelanggan:**
* **Cluster 0 (24 pelanggan):** *High-Value Loyalist* — kunjungan tinggi (`23,04` kali/bulan) dan belanja tinggi (`114,46` ribu Rp).
* **Cluster 1 (35 pelanggan):** *Occasional / Low-Activity* — kunjungan rendah (`5,26` kali/bulan) dan belanja rendah (`32,14` ribu Rp).
* **Cluster 2 (31 pelanggan):** *Frequent Low-Spender* — sering berkunjung (`18,23` kali/bulan) dengan nominal belanja hemat (`34,29` ribu Rp).
* **Cluster 3 (30 pelanggan):** *Big Spender / Jarang Datang* — jarang berkunjung (`9,10` kali/bulan) tetapi nominal belanja tinggi (`91,23` ribu Rp).



### Bagian B – PCA + K-Means (`Smartphone_Data.csv`)

* **Reduksi Dimensi:** `(120, 7)` menjadi `(120, 2)`
* **Explained Variance Ratio:**
* `PC1`: **44.52%** (`0.445208`) — sumbu kelas spesifikasi & harga (`Harga`, `RAM`, `Storage`, `Kamera`)
* `PC2`: **34.43%** (`0.344265`) — sumbu dimensi fisik & daya (`Berat`, `Baterai`, `Layar`)
* **Total Informasi Terangkum:** **78.95%**


* **Jumlah Cluster Terpilih ($K$):** `4`
* **Inertia ($K = 4$):** `57.99` (`57.985300`)
* **Silhouette Score ($K = 4$):** `0.709` (`0.709143`)
* **Profil 4 Segmen & Prediksi Smartphone Baru:**
* **Cluster 0 (33 unit):** *Mid-Range Compact* $\rightarrow$ Prediksi **H4**
* **Cluster 1 (30 unit):** *Entry-Level Hemat* $\rightarrow$ Prediksi **H1**
* **Cluster 2 (30 unit):** *Gaming / Baterai Jumbo* $\rightarrow$ Prediksi **H3**
* **Cluster 3 (27 unit):** *Flagship Premium* $\rightarrow$ Prediksi **H2**



### Bagian C – Reinforcement Learning: Q-Learning (`Maze_Map.csv`)

* **Ukuran Labirin:** `7 × 9` (`S` di `(0, 0)`, `G` di `(6, 0)`, lumpur `M` di `(3, 1)`)
* **Performa Pelatihan (500 Episode):** Rata-rata reward meningkat dari **`-46.58`** (50 episode awal) menjadi **`+8.62`** (50 episode akhir).
* **Jalur Optimal Hasil Q-Learning:**
* **Rute:** `[(0, 0), (1, 0), (2, 0), (2, 1), (2, 2), (3, 2), (4, 2), (4, 1), (4, 0), (5, 0), (6, 0)]`
* **Jumlah Langkah:** `10 langkah` (memutar menghindari lumpur `M`)
* **Total Reward:** `+11`


* **Eksperimen Reward Lumpur:** Pada penalti ringan (`-1` dan `-2`), agen melewati lumpur dalam `8 langkah` (reward `+13` dan `+12`), sedangkan pada penalti berat (`-5` dan `-10`), agen beralih memutar dalam `10 langkah` (reward `+11`).

### Bonus – Perbandingan dengan Scikit-Learn

* Selisih maksimum `StandardScaler` bernilai `0.000000`, serta nilai `inertia`, `silhouette_score`, dan `explained_variance_ratio_` identik sepenuhnya antara implementasi mandiri NumPy dan `scikit-learn`.
