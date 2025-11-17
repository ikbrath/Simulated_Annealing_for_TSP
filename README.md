# Simulated_Annealing_for_TSP

## Deskripsi
Program ini mengimplementasikan algoritma **Simulated Annealing** untuk menyelesaikan masalah **Traveling Salesman Problem (TSP)**. TSP adalah masalah optimasi yang mencari rute terpendek untuk mengunjungi setiap kota tepat sekali dan kembali ke kota asal. Program ini memanfaatkan Simulated Annealing sebagai teknik optimasi untuk menemukan solusi mendekati optimal.

### Algoritma Simulated Annealing
Simulated Annealing adalah algoritma optimasi yang terinspirasi dari proses fisik penurunan suhu. Algoritma ini melakukan eksplorasi solusi dengan menerima solusi yang lebih buruk pada awalnya untuk menghindari terjebak di solusi lokal, namun semakin lama semakin fokus pada pencarian solusi yang lebih baik seiring berkurangnya temperatur.

---

## Struktur Program

### 1. **Fungsi `calculate_total_distance(route, cities)`**
   Fungsi ini digunakan untuk menghitung total jarak perjalanan berdasarkan urutan kota yang dikunjungi. Fungsi ini akan menghitung jarak antar dua kota berturut-turut, serta jarak dari kota terakhir kembali ke kota pertama.

### 2. **Fungsi `generate_neighbor(route)`**
   Fungsi ini menghasilkan solusi tetangga dengan menukar dua kota acak dalam rute yang ada. Solusi ini digunakan untuk mengeksplorasi ruang pencarian dan menemukan solusi yang lebih baik.

### 3. **Fungsi `simulated_annealing(cities)`**
   Fungsi utama yang menjalankan algoritma Simulated Annealing. Dalam fungsi ini, dimulai dengan rute acak dan solusi tetangga dihasilkan secara iteratif. Solusi yang lebih buruk diterima dengan probabilitas yang bergantung pada suhu, yang berkurang seiring waktu.

### 4. **Fungsi `plot_route(route, cities)`**
   Fungsi ini memvisualisasikan solusi terbaik yang ditemukan oleh algoritma. Visualisasi berupa grafik yang menunjukkan posisi kota dan jalur yang dilalui.

### 5. **Fungsi `main()`**
   Fungsi utama untuk menjalankan program. Dalam fungsi ini, kota-kota dengan koordinat acak dihasilkan, kemudian algoritma Simulated Annealing dijalankan, dan hasil rute terbaik beserta jarak totalnya ditampilkan. Selain itu, fungsi ini juga menampilkan visualisasi rute terbaik.

---

## Instalasi

1. Pastikan Python 3.x terpasang di sistem Anda. Anda dapat mengunduhnya di [situs resmi Python](https://www.python.org/downloads/).

2. Instal pustaka yang diperlukan dengan menjalankan perintah berikut di terminal:

   ```bash
   pip install matplotlib
   ```

   Pustaka yang dibutuhkan untuk visualisasi rute adalah **Matplotlib**, yang digunakan untuk menggambar jalur kota yang dilalui.

---

## Penggunaan

1. Salin kode dari file Python yang disediakan ke dalam file bernama `tsp_simulated_annealing.py` di sistem Anda.

2. Jalankan program dengan perintah:

   ```bash
   python tsp_simulated_annealing.py
   ```

3. Program akan menghasilkan 10 kota acak dengan koordinat (x, y), menjalankan algoritma Simulated Annealing untuk menemukan rute terbaik, dan menampilkan hasilnya:

   - **Rute Terbaik**: Urutan kota yang harus dikunjungi untuk mendapatkan jarak terpendek.
   - **Jarak Total**: Jarak total dari rute terbaik yang ditemukan.
   - **Visualisasi**: Plot yang menunjukkan kota-kota dan jalur yang dilalui.

---

## Laporan

### Pendahuluan
Masalah Traveling Salesman Problem (TSP) adalah masalah klasik dalam optimasi yang membutuhkan pencarian rute terpendek untuk mengunjungi setiap kota tepat sekali dan kembali ke kota asal. Mengingat kompleksitas masalah ini, digunakan pendekatan **Simulated Annealing** untuk mencari solusi yang mendekati optimal.

### Penjelasan Algoritma Simulated Annealing
Simulated Annealing dimulai dengan solusi acak dan secara iteratif menghasilkan solusi tetangga dengan mengganti dua kota dalam rute. Solusi yang lebih buruk dapat diterima dengan probabilitas yang bergantung pada suhu, yang secara bertahap menurun. Ini memungkinkan algoritma untuk menghindari terjebak pada solusi suboptimal dan memperbaiki solusi ke arah yang lebih baik.

### Struktur Program
- **Perhitungan Jarak Total**: Fungsi untuk menghitung jarak yang ditempuh berdasarkan urutan kota yang dikunjungi.
- **Solusi Tetangga**: Fungsi yang mengubah rute saat ini dengan menukar dua kota secara acak.
- **Simulated Annealing**: Algoritma yang mengeksplorasi solusi ruang secara bertahap dengan menerima solusi lebih buruk pada awalnya dan lebih fokus pada solusi yang lebih baik seiring berjalannya waktu.
- **Visualisasi Rute Terbaik**: Fungsi yang menampilkan hasil dalam bentuk grafik untuk memvisualisasikan jalur yang diambil.

### Hasil dan Kesimpulan
Program ini berhasil mengimplementasikan Simulated Annealing untuk menyelesaikan TSP dengan menghasilkan solusi yang sangat baik dalam waktu yang relatif singkat. Meskipun solusi yang ditemukan mungkin tidak selalu optimal, program ini dapat menangani sejumlah kota yang cukup besar dan memberikan solusi mendekati optimal.

---

## Kontribusi
Program ini dapat dikembangkan lebih lanjut dengan:
- Meningkatkan jumlah kota untuk pengujian algoritma pada kasus yang lebih besar.
- Menerapkan teknik optimasi lainnya untuk perbandingan hasil, seperti algoritma genetika atau ant colony optimization.

---

## Lisensi
Program ini disediakan di bawah lisensi MIT. Anda dapat menggunakannya, memodifikasinya, dan mendistribusikannya sesuai kebutuhan Anda.
