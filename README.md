# Simulasi Pencarian Jalur NPC (Intelligent Search)

Aplikasi simulasi berbasis web untuk memvisualisasikan dan membandingkan algoritma pencarian jalur (*pathfinding*) pada kecerdasan buatan: **A* (A-Star)**, **Breadth-First Search (BFS)**, dan **Greedy Best-First Search**. Proyek ini dibuat untuk memenuhi tugas UAS mata kuliah Kecerdasan Buatan.

---

## 📋 Daftar Isi
1. [Fitur Utama](#fitur-utama)
2. [Dependensi & Kebutuhan Sistem](#dependensi--kebutuhan-sistem)
3. [Basis Pengetahuan & Data Contoh Input](#basis-pengetahuan--data-contoh-input)
4. [Instruksi Menjalankan Aplikasi](#instruksi-menjalankan-aplikasi)
5. [Cara Penggunaan Simulasi](#cara-penggunaan-simulasi)

---

## ✨ Fitur Utama
* **Perbandingan Multi-Algoritma:** Menjalankan A*, BFS, dan Greedy Best-First secara bersamaan atau terpisah.
* **Dua Pilihan Heuristik:** Mendukung perhitungan jarak **Manhattan** ($|x_1 - x_2| + |y_1 - y_2|$) dan **Euclidean** ($\sqrt{(x_1 - x_2)^2 + (y_1 - y_2)^2}$).
* **Editor Grid Interaktif:** Pengguna dapat mengubah ukuran peta ($10 \times 10$ hingga $20 \times 20$), membuat rintangan acak, atau mengklik sel secara manual untuk mengubah jenis medan.
* **Metrik Evaluasi Real-Time:** Menampilkan jumlah langkah, total biaya perjalanan (*path cost*), jumlah simpul yang diekspansi (*visited nodes*), waktu eksekusi (ms), serta log 12 langkah ekspansi pertama.
* **Mode Gelap & Terang Otomatis:** Menyesuaikan tema tampilan dengan pengaturan sistem operasi pengguna.

---

## 📦 Dependensi & Kebutuhan Sistem

Aplikasi ini dibangun menggunakan teknologi web standar murni (*Vanilla Web Stack*) tanpa memerlukan pustaka eksternal atau *framework* tambahan:

* **HTML5:** Struktur antarmuka dan tata letak semantik.
* **CSS3:** Styling responsif menggunakan CSS Grid, Flexbox, dan CSS Custom Properties (Variables).
* **JavaScript (ES6+):** Implementasi logika algoritma pencarian jalur, manipulasi DOM, dan pengukuran performa (`performance.now()`).

**Kebutuhan Lingkungan:**
* Tidak memerlukan Node.js, Python, kompilator, atau koneksi internet (*offline-ready*).
* Hanya membutuhkan peramban web (*web browser*) modern seperti Google Chrome, Mozilla Firefox, Microsoft Edge, atau Safari versi terbaru.

---

## 🧠 Basis Pengetahuan & Data Contoh Input

Dalam sistem pencarian cerdas ini, lingkungan (*environment*) direpresentasikan dalam bentuk matriks 2D berukuran $N \times N$ dengan aturan representasi dan biaya pergerakan sebagai berikut:

### 1. Representasi Medan & Bobot Biaya (*Terrain Cost*)
Setiap sel pada peta memiliki nilai representasi dan biaya langkah ($g(n)$) yang berbeda:

| Simbol Peta | Kode Internal | Jenis Medan | Biaya Langkah | Keterangan |
| :---: | :---: | :--- | :---: | :--- |
| `.` | `0` | Lahan Kosong | `1` | Dapat dilewati dengan biaya normal. |
| `#` | `1` | Dinding / Rintangan | `∞` (0) | Tidak dapat dilewati oleh NPC. |
| `~` | `2` | Medan Lumpur | `3` | Dapat dilewati, namun membutuhkan biaya 3x lebih besar. |
| `S` | - | Titik Awal (*Start*) | `0` | Posisi awal NPC memulai pencarian. |
| `G` | - | Titik Tujuan (*Goal*) | - | Target akhir yang harus dicapai NPC. |

### 2. Model Algoritma & Heuristik
* **A* Search:** Mengevaluasi simpul berdasarkan fungsi $f(n) = g(n) + h(n)$. Menjamin jalur paling optimal (biaya terendah) selama fungsi heuristik $h(n)$ bersifat *admissible* (tidak melebihi biaya sebenarnya).
* **Breadth-First Search (BFS):** Mengeksplorasi simpul secara melebar menggunakan antrean FIFO. Menemukan jalur dengan jumlah langkah paling sedikit, namun mengabaikan bobot biaya medan (seperti lumpur).
* **Greedy Best-First Search:** Mengevaluasi simpul hanya berdasarkan nilai heuristik $f(n) = h(n)$. Eksekusi cenderung cepat menuju target, namun tidak menjamin jalur dengan biaya optimal.

### 3. Contoh Data Input (Skenario Bawaan)
Aplikasi sudah dilengkapi dengan 5 skenario pengujian standar untuk menguji perilaku masing-masing algoritma:

1. **Skenario 1 – Lahan Kosong:** Grid $10 \times 10$ tanpa rintangan dari `(0,0)` ke `(9,9)` untuk menguji efisiensi dasar eksplorasi simpul.
2. **Skenario 2 – Tembok dengan Celah:** Rintangan vertikal membelah peta dengan satu celah di bagian bawah untuk menguji kemampuan algoritma menghindari jalan buntu.
3. **Skenario 3 – Labirin:** Jalur berliku kompleks untuk menguji ketahanan pencarian pada ruang keadaan yang bercabang.
4. **Skenario 4 – Medan Lumpur:** Area lumpur (`~`) ditempatkan di jalur lurus antara `S` `(5,0)` dan `G` `(5,9)`. Menguji perbedaan antara **A*** (yang akan memutar menghindari lumpur demi biaya murah) dan **BFS** (yang akan menerobos lumpur demi langkah terpendek).
5. **Skenario 5 – Tujuan Terkurung:** Titik `G` dikelilingi penuh oleh dinding `#` untuk menguji penanganan kondisi *no solution* (jalur tidak ditemukan).

---

## 🚀 Instruksi Menjalankan

Karena aplikasi ini berupa berkas HTML tunggal (*single-file application*), Anda dapat menjalankannya dengan salah satu cara berikut:

### Cara 1: Langsung Melalui Browser (Paling Mudah)
1. Pastikan berkas `index.html` sudah tersimpan di komputer Anda.
2. Klik dua kali (*double-click*) pada berkas `index.html`, atau klik kanan lalu pilih **Open with** > pilih browser favorit Anda (Chrome/Edge/Firefox).
3. Aplikasi akan langsung terbuka dan siap digunakan.

### Cara 2: Menggunakan Ekstensi Live Server (VS Code)
1. Buka folder proyek di **Visual Studio Code**.
2. Pastikan ekstensi **Live Server** sudah terpasang.
3. Klik kanan pada berkas `index.html` dan pilih **Open with Live Server**.

### Cara 3: Menggunakan Server Lokal Sederhana (Opsional)
Jika ingin menjalankannya melalui protokol HTTP lokal menggunakan terminal:
```bash
# Menggunakan Python 3
python -m http.server 8000

# Kemudian buka browser dan akses:
# http://localhost:8000
```

---

## 🎮 Cara Penggunaan Simulasi

1. **Pilih Peta:** Pilih salah satu dari 5 skenario pada menu dropdown **Skenario uji**, atau klik tombol **Buat grid kosong** / **Acak dinding**.
2. **Modifikasi Manual:** Klik pada kotak-kotak di dalam grid untuk mengubah jenis medan secara siklik (*Kosong $\rightarrow$ Dinding $\rightarrow$ Lumpur*).
3. **Atur Koordinat:** Ubah nilai baris dan kolom untuk titik awal (`S`) dan tujuan (`G`) jika diperlukan (indeks dimulai dari `0` hingga `N-1`).
4. **Pilih Metode:** Pilih algoritma tertentu atau pilih **Bandingkan semua**, lalu tentukan fungsi **Heuristik** (`Manhattan` atau `Euclidean`).
5. **Eksekusi:** Klik tombol **Jalankan**. Visualisasi jalur (kuning) dan area yang dikunjungi (biru) akan tampil di grid beserta tabel perbandingan metrik di bagian bawah.
