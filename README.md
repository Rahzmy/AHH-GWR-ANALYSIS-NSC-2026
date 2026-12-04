# AHH-GWR-ANALYSIS-NSC-2026

Repository ini berisi kode dan dokumentasi analisis **Angka Harapan Hidup (AHH) menggunakan Geographically Weighted Regression (GWR)** untuk kabupaten/kota di Pulau Jawa dan Sumatra. Alur kerja mencakup penyiapan data menggunakan Python serta analisis statistik dan spasial menggunakan R.

**Penting — Kerahasiaan Data:** Data penelitian tidak dipublikasikan dalam repository ini karena bersifat rahasia dan/atau penggunaannya dibatasi. Repository hanya menyediakan kode, dokumentasi, dan penjelasan metodologi. Jangan mengunggah, membagikan, atau mendistribusikan data mentah maupun data hasil olahan yang bersifat rahasia tanpa izin dari pihak yang berwenang.

## Tujuan

1. Menyiapkan data indikator kabupaten/kota untuk analisis spasial.
2. Membentuk dataset analisis tahun 2025 untuk wilayah Pulau Jawa dan Sumatra.
3. Melakukan analisis deskriptif dan pemeriksaan multikolinieritas.
4. Mengestimasi dan membandingkan model regresi global **Ordinary Least Squares (OLS)** dengan **Geographically Weighted Regression (GWR)**.
5. Mengidentifikasi variasi koefisien dan signifikansi hubungan antarvariabel pada tingkat kabupaten/kota.
6. Menyajikan hasil analisis melalui tabel dan peta tematik.

## Cakupan Analisis

| Aspek | Keterangan |
|---|---|
| Wilayah kajian | Pulau Jawa dan Sumatra |
| Unit analisis | Kabupaten/kota |
| Periode penyiapan data | 2022–2025 |
| Periode pemodelan spasial | 2025 |
| Metode | Regresi global OLS dan Geographically Weighted Regression (GWR) |
| Perangkat analisis | Python dan R |

Jumlah observasi yang digunakan dalam analisis mengikuti data akhir yang berhasil dipadankan dan lolos pemeriksaan kualitas data. Jumlah tersebut dapat berbeda apabila data atau proses penyiapan diperbarui.

## Variabel Penelitian

| Peran | Variabel | Nama kolom yang digunakan dalam skrip |
|---|---|---|
| Respons (Y) | Angka Harapan Hidup | `AHH` |
| Prediktor | Indeks Kualitas Pembangunan | `IKP` |
| Prediktor | Persentase Penduduk Miskin | `Kemiskinan` |
| Prediktor | Rata-rata Lama Sekolah | `Rata_Lama_Sekolah` |
| Prediktor | Akses Sanitasi | `Akses_Sanitasi` |
| Prediktor | Akses Sarana Kesehatan | `Akses_Sarana_Kesehatan` |
| Koordinat | Garis lintang | `Latitude` |
| Koordinat | Garis bujur | `Longitude` |

Definisi operasional dan satuan setiap variabel mengikuti sumber data penelitian. Pastikan kembali metadata sumber sebelum melakukan interpretasi atau membandingkan hasil.

## Struktur Repository

File utama dalam repository:

```text
AHH-GWR-ANALYSIS-NSC-2026/
├── README.md
├── LICENSE
├── Data Wraggring NSC 2026.ipynb
├── NSC_Staria Data_2026.Rmd
└── NSC_Makalah_SD2026010000423.pdf
```

Nama file dapat disesuaikan apabila terdapat perubahan pada repository. **File data penelitian tidak disertakan** karena kerahasiaan dan pembatasan akses data.

## Alur Analisis

### 1. Penyiapan Data dengan Python

Notebook `Data Wraggring NSC 2026.ipynb` digunakan untuk menyiapkan data sebelum pemodelan spasial. Tahapan yang tercantum dalam notebook meliputi:

1. Membaca data indikator, koordinat kabupaten/kota, dan data kemiskinan dari sumber yang telah disiapkan secara lokal.
2. Menangani nama provinsi yang kosong pada struktur data sumber.
3. Mengambil indikator tahunan 2022–2025 berdasarkan indeks kolom yang ditentukan dalam notebook.
4. Mengubah data menjadi format panel (*long format*).
5. Memfilter wilayah yang termasuk dalam cakupan Pulau Jawa dan Sumatra.
6. Memeriksa nilai hilang, khususnya pada data tahun 2025.
7. Mengimputasi nilai `Akses_Sanitasi` tahun 2025 yang hilang menggunakan tren historis apabila memenuhi kondisi dalam skrip. Hasil imputasi dibatasi pada rentang 0–100.
8. Menstandarkan penulisan nama kabupaten/kota untuk membantu proses penggabungan.
9. Menggabungkan data indikator dengan data kemiskinan dan koordinat geografis.
10. Menghapus observasi yang masih memiliki nilai hilang dan duplikasi kabupaten/kota.
11. Mengekspor dataset akhir untuk digunakan dalam analisis R.

**Output yang dituju oleh notebook:** `Data_GWR_2025_Kemiskinan.csv`.

> File input dan output tersebut tidak disediakan di repository ini. Pengguna yang memiliki otorisasi perlu menyiapkan file pada lingkungan lokal dan menyesuaikan lokasi file di dalam notebook.

### 2. Analisis Statistik dan GWR dengan R

Dokumen `NSC_Staria Data_2026.Rmd` berisi tahapan analisis berikut:

1. Mengimpor dataset hasil penyiapan Python.
2. Membentuk objek spasial menggunakan koordinat `Longitude` dan `Latitude`.
3. Menghitung statistik deskriptif variabel penelitian.
4. Membuat peta sebaran AHH.
5. Memeriksa multikolinieritas menggunakan **Variance Inflation Factor (VIF)**.
6. Mengestimasi model regresi global OLS.
7. Melakukan uji diagnostik residual menggunakan Shapiro-Wilk dan Breusch-Pagan.
8. Membandingkan enam kombinasi kernel GWR: Gaussian, Bisquare, dan Exponential, masing-masing dalam skema adaptive dan fixed.
9. Menentukan bandwidth dan mengestimasi model GWR.
10. Membandingkan kinerja model OLS dan GWR.
11. Mengekstraksi koefisien lokal dan melakukan pengujian signifikansi lokal.
12. Membuat peta signifikansi variabel, *local R-squared*, dan koefisien lokal setiap prediktor.
13. Menyimpan tabel dan visualisasi hasil analisis.

## Kebutuhan Perangkat dan Paket

### Python

Notebook dapat dijalankan menggunakan Jupyter Notebook atau Google Colab. Paket utama yang digunakan:

- `pandas`
- `openpyxl` untuk membaca file Excel

Instalasi:

```bash
pip install pandas openpyxl
```

Notebook menggunakan direktori `/content/` pada bagian ekspor. Jika dijalankan di komputer lokal, sesuaikan path input dan output dengan struktur folder yang digunakan.

### R

Paket yang digunakan dalam dokumen R Markdown:

- `GWmodel`
- `sp`
- `sf`
- `ggplot2`
- `maps`
- `viridis`
- `dplyr`
- `car`
- `lmtest`
- `knitr`
- `rmarkdown`

Instalasi paket:

```r
install.packages(c(
  "GWmodel", "sp", "sf", "ggplot2", "maps",
  "viridis", "dplyr", "car", "lmtest",
  "knitr", "rmarkdown"
))
```

## Cara Menjalankan

### A. Menjalankan Notebook Python

1. Pastikan Anda memiliki izin untuk mengakses seluruh data input yang diperlukan.
2. Siapkan file sumber data pada direktori lokal atau Google Colab yang aman.
3. Buka `Data Wraggring NSC 2026.ipynb`.
4. Periksa dan sesuaikan path pembacaan file pada notebook.
5. Jalankan seluruh cell secara berurutan.
6. Periksa hasil pemeriksaan nilai hilang, hasil penggabungan, dan jumlah kabupaten/kota.
7. Simpan dataset hasil penyiapan pada lokasi yang aman dan hanya dapat diakses pihak berwenang.

### B. Menjalankan Analisis R Markdown

1. Pastikan dataset hasil penyiapan tersedia dan dapat diakses secara sah.
2. Buka `NSC_Staria Data_2026.Rmd` menggunakan RStudio.
3. Sesuaikan variabel `lokasi_file` agar menunjuk ke dataset pada komputer Anda.
4. Sesuaikan `folder_output` untuk menentukan direktori penyimpanan hasil.
5. Pastikan seluruh paket R telah terpasang.
6. Jalankan proses **Knit** untuk menghasilkan laporan HTML beserta tabel dan visualisasi.

## Output Analisis

Skrip R dirancang untuk menghasilkan:

- Dataset hasil estimasi koefisien lokal GWR.
- Tabel VIF.
- Tabel estimasi model global OLS.
- Tabel uji diagnostik.
- Tabel perbandingan kernel.
- Tabel perbandingan model OLS dan GWR.
- Peta sebaran AHH.
- Peta signifikansi lokal.
- Peta *local R-squared*.
- Peta koefisien lokal untuk setiap prediktor.

Nama file output yang ditentukan dalam skrip antara lain:

```text
Hasil_Koefisien_Lokal_GWR_Jawa_Sumatra.csv
Tabel_VIF.csv
Tabel_Model_Global.csv
Tabel_Diagnostik.csv
Tabel_Perbandingan_Kernel.csv
Tabel_Perbandingan_OLS_vs_GWR.csv
Peta_Deskriptif_AHH.png
Peta_Signifikansi_GWR.png
```

Output hasil analisis yang mengandung informasi rahasia juga tidak boleh dipublikasikan tanpa persetujuan pemilik data atau pihak yang berwenang.

## Catatan Reproduksibilitas

Sebelum menjalankan atau mengembangkan analisis, perhatikan hal-hal berikut:

1. **Kesesuaian nama variabel respons.** Notebook menamai salah satu indikator hasil ekstraksi sebagai `Indeks_Kesehatan`, sedangkan formula dalam R Markdown menggunakan `AHH`. Pastikan indikator yang dimaksud memang AHH dan lakukan penyesuaian nama kolom secara eksplisit apabila diperlukan.
2. **Kesesuaian kolom input.** R Markdown membutuhkan kolom `AHH`, `IKP`, `Kemiskinan`, `Rata_Lama_Sekolah`, `Akses_Sanitasi`, `Akses_Sarana_Kesehatan`, `Latitude`, dan `Longitude`.
3. **Kesesuaian cakupan wilayah.** Periksa kembali hasil pemadanan nama kabupaten/kota dan koordinat agar tidak ada wilayah yang hilang atau salah dipasangkan.
4. **Imputasi nilai hilang.** Dokumentasikan wilayah dan nilai yang diimputasi sebelum menginterpretasikan hasil.
5. **Taraf signifikansi.** Kode R Markdown menggunakan α = 10% untuk pengujian signifikansi lokal. Interpretasi hasil perlu mengikuti taraf tersebut secara konsisten.
6. **Pemilihan kernel dan bandwidth.** Pastikan kernel dan bandwidth yang digunakan pada estimasi akhir konsisten dengan hasil evaluasi kombinasi kernel.
7. **Path file.** Lokasi file pada notebook dan R Markdown perlu disesuaikan dengan lingkungan masing-masing pengguna.
8. **Kerahasiaan.** Jangan memasukkan data rahasia, kredensial, atau informasi yang dapat mengidentifikasi unit observasi ke dalam commit publik.

## Kerahasiaan dan Penggunaan Data

Data penelitian yang digunakan dalam analisis ini **dirahasiakan dan tidak disertakan dalam repository GitHub**. Pembatasan ini diterapkan untuk menjaga kerahasiaan data serta mematuhi ketentuan akses dan penggunaan data dari sumber terkait.

- Repository ini membagikan kode dan dokumentasi analisis, bukan data penelitian.
- Pengguna bertanggung jawab memastikan bahwa mereka memiliki izin yang diperlukan sebelum mengakses atau mengolah data.
- Dilarang mengunggah ulang atau menyebarluaskan data mentah maupun hasil olahan yang bersifat rahasia.
- Hasil analisis hanya boleh dibagikan apabila telah memperoleh persetujuan dari pihak yang berwenang dan tidak mengungkap informasi yang dilindungi.

## Lisensi

Repository ini menggunakan [MIT License](LICENSE).
Copyright (c) 2026 Rahzmy.


Lisensi ini berlaku untuk kode dan dokumentasi yang hak penggunaannya dimiliki oleh pemegang hak cipta. Lisensi ini tidak mencakup dataset penelitian yang bersifat rahasia maupun data pihak ketiga.

Lisensi MIT berlaku untuk kode dan materi repository yang haknya dimiliki oleh pemegang hak cipta. Lisensi ini **tidak memberikan hak atas dataset pihak ketiga, data penelitian rahasia, maupun materi lain yang penggunaannya dibatasi**.

## Referensi Metode

- Anselin, L. (1988). *Spatial Econometrics: Methods and Models*. Kluwer Academic Publishers.
- Fotheringham, A. S., Brunsdon, C., & Charlton, M. (2002). *Geographically Weighted Regression: The Analysis of Spatially Varying Relationships*. Wiley.

---

**AHH-GWR-ANALYSIS-NSC-2026**  
*Dokumentasi kode dan alur analisis penelitian NSC 2026.*
