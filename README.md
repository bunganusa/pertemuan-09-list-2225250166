# Pertemuan 09 - List dan Pengolahan Data Numerik
**Nama:** Bunga Nusa Pertiwi  
**NIM:** 2225250166  
**Kelas:** 3F  

## Tujuan
Mengolah kumpulan data numerik dengan list Python: membuat list berisi minimal 10 data angka, mengakses elemen (indeks dan slicing), memodifikasi elemen (menambah dengan `append`, menghapus elemen, serta mengurutkan dengan `sort`), menelusuri list dengan perulangan, menghitung minimal tiga ukuran statistik (total, rata-rata, nilai terkecil, nilai terbesar, dan median), serta menyusun fungsi yang menerima list sebagai parameter. Praktik inti berupa program analisis nilai mahasiswa dengan batas kelulusan 60.

## Struktur Program
```text
pertemuan-09-list-2225250166/
|-- README.md
|-- .gitignore
|-- latihan/
|   |-- 01_buat_list.py
|   |-- 02_indeks_slicing.py
|   |-- 03_manipulasi_list.py
|   |-- 04_agregasi_nilai.py
|   |-- 05_filter_kelulusan.py
|   `-- 06_fungsi_statistik.py
`-- praktik/
    `-- analisis_nilai_mahasiswa.py
```

| File | Isi |
| :--- | :--- |
| `01_buat_list.py` | Membuat list lima nilai, menampilkan list dan jumlah elemennya |
| `02_indeks_slicing.py` | Mengambil elemen pertama, terakhir, tiga elemen awal, dan indeks 1 sampai 3 |
| `03_manipulasi_list.py` | Mengubah, menambah (`append`), menyisipkan (`insert`), menghapus (`remove`), dan mengurutkan (`sort`) elemen |
| `04_agregasi_nilai.py` | Menghitung total, rata-rata, minimum, maksimum, dan median |
| `05_filter_kelulusan.py` | Menyaring nilai yang lulus (batas 60) dan menghitung jumlahnya |
| `06_fungsi_statistik.py` | Fungsi `rata_rata(data)` yang aman untuk list kosong |
| `praktik/analisis_nilai_mahasiswa.py` | Program analisis nilai 10 mahasiswa dengan fungsi `rata_rata` dan `nilai_lulus` |

## Operasi Dasar List yang Digunakan
1. **Akses Indeks & Slicing (`nilai[0]`, `nilai[-1]`, `nilai[1:4]`):** Mengambil nilai terendah setelah diurutkan, nilai tertinggi, dan potongan data tertentu.
2. **Menambah Elemen (`append()`):** Menambahkan data nilai baru ke dalam list utama maupun menyusun list baru khusus nilai yang lulus.
3. **Menghapus Elemen (`remove()` / `pop()`):** Menghapus data nilai yang tidak valid atau nilai percobaan dari list.
4. **Mengurutkan Elemen (`sort()`):** Mengurutkan daftar nilai mahasiswa dari terkecil hingga terbesar untuk memudahkan pencarian nilai ekstrem dan median.

## Cara Menjalankan
```bash
python3 praktik/analisis_nilai_mahasiswa.py
```
*(Pada Windows, gunakan `python` sebagai ganti `python3`)*

### Contoh Masukan dan Keluaran
**Masukan (Data List 10 Nilai Mahasiswa):**
`[78, 55, 90, 67, 60, 82, 45, 71, 88, 59]`

**Keluaran:**
```text
Data               : [78, 55, 90, 67, 60, 82, 45, 71, 88, 59]
Data terurut       : [45, 55, 59, 60, 67, 71, 78, 82, 88, 90]
Banyak data        : 10
Total              : 695
Rata-rata          : 69.50
Minimum            : 45
Maksimum           : 90
Median             : 69.00
Nilai lulus        : [78, 90, 67, 60, 82, 71, 88]
Jumlah lulus       : 7
Belum lulus        : 3
```

## Algoritma
1. Siapkan list `nilai` yang berisi minimal 10 data angka.
2. Lakukan operasi dasar list (`append`, `remove`, `sort`, serta akses indeks).
3. Hitung banyak data dengan `len()`.
4. Hitung ukuran statistik: total (`sum()`), rata-rata (`sum() / len()`), minimum (`min()`), maksimum (`max()`), serta median dari list yang sudah diurutkan dengan `sort()`.
5. Telusuri setiap nilai dengan perulangan `for` dan periksa kelulusan dengan syarat `if x >= batas`.
6. Tambahkan nilai yang lulus ke list baru menggunakan `append()`.
7. Hitung jumlah siswa yang belum lulus dari selisih banyak data dikurangi jumlah lulus.
8. Tampilkan seluruh hasil perhitungan statistik dengan `f-string`.

*Catatan Fungsi:* Fungsi `rata_rata(data)` mengembalikan `0` jika list kosong (`len(data) == 0`) agar terhindar dari `ZeroDivisionError`. Fungsi `nilai_lulus(data, batas=60)` mengembalikan list nilai yang memenuhi batas kelulusan.

## Test Case
| No | Data | Yang Diperiksa | Hasil yang Diharapkan | Hasil Aktual | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | `[60, 70, 80]` | Rata-rata | `70.00` | `70.00` | Berhasil |
| 2 | `[60, 70, 80]` | Minimum / maksimum | `60` / `80` | `60` / `80` | Berhasil |
| 3 | `[60, 70, 80]` | Jumlah lulus | `3` | `3` | Berhasil |
| 4 | `[59, 60, 61]` | Batas kelulusan | `2 lulus` | `2 lulus` | Berhasil |
| 5 | `[]` | Penanganan list kosong pada fungsi `rata_rata` | Tidak error | Mengembalikan `0`, tidak error | Berhasil |

*Catatan test case nomor 4:* nilai `59` tidak lulus, sedangkan `60` dan `61` lulus. Ini membuktikan batas kelulusan memakai operator `>=` (nilai `60` dihitung lulus).

## Refleksi
- **Pemahaman Konsep List:** Indeks Python dimulai dari `0` dan indeks negatif menghitung dari belakang (`-1` adalah elemen terakhir). Pada slicing `nilai[1:4]`, indeks akhir tidak ikut diambil, jadi yang terambil adalah indeks `1`, `2`, dan `3`. Selain itu, method `sort()` mengubah urutan elemen langsung di dalam list sehingga mempermudah pengecekan nilai minimum (`data[0]`), maksimum (`data[-1]`), dan median.
- **Perbaikan Kesalahan:** Rata-rata dari list kosong akan menimbulkan `ZeroDivisionError` karena dibagi `len(data)` yang bernilai `0`. Saya memperbaikinya dengan memeriksa `len(data) == 0` terlebih dahulu dan mengembalikan `0`. Satu test case saja tidak cukup; data normal, nilai batas (`60`), dan list kosong perlu diuji.

## Sumber dan Bantuan
- Bahan Ajar Pertemuan 9 (Algoritma dan Pemrograman, Untirta, 2026/2027 Ganjil).
- Python 3 Documentation: Data Structures.
- Bantuan AI digunakan untuk membantu menyusun README dan memeriksa hasil test case. Kode dan alasan pemilihan operasi list dapat saya jelaskan.