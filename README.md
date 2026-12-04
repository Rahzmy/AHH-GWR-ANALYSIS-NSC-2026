from pathlib import Path

readme = r"""# Analisis Spasial Angka Harapan Hidup (AHH) Menggunakan Geographically Weighted Regression (GWR)

Repository ini berisi alur penyiapan data dan analisis spasial untuk mengkaji faktor-faktor yang berhubungan dengan **Angka Harapan Hidup (AHH)** pada kabupaten/kota di Pulau Jawa dan Sumatra. Analisis menggunakan pendekatan **Geographically Weighted Regression (GWR)** untuk mengakomodasi kemungkinan perbedaan hubungan antarvariabel di setiap wilayah.

> **Catatan:** Dokumentasi ini disusun berdasarkan notebook `Data Wraggring NSC 2026.ipynb`, dokumen analisis `NSC_Staria Data_2026.Rmd`, dan makalah `NSC_Makalah_SD2026010000423.pdf` yang disertakan dalam repository.

## Tujuan

1. Menyiapkan dan menggabungkan data indikator kabupaten/kota untuk kebutuhan analisis spasial.
2. Membentuk dataset tahun 2025 untuk wilayah Pulau Jawa dan Sumatra.
3. Melakukan analisis deskriptif dan pemeriksaan multikolinieritas.
4. Membandingkan model regresi global **Ordinary Least Squares (OLS)** dengan model lokal **GWR**.
5. Memetakan variasi koefisien dan signifikansi lokal setiap prediktor.

## Cakupan Penelitian

- **Wilayah:** 259 kabupaten/kota di Pulau Jawa dan Sumatra.
- **Periode data:** 2022–2025 untuk proses penyiapan data; 2025 untuk pemodelan spasial sebagaimana dijelaskan dalam makalah.
- **Unit analisis:** Kabupaten/kota.
- **Metode utama:** OLS dan Geographically Weighted Regression (GWR).
- **Taraf signifikansi lokal:** 10%.

## Variabel Penelitian

| Peran | Variabel | Keterangan | Satuan |
|---|---|---|---|
| Respons (Y) | AHH | Angka Harapan Hidup | Tahun |
| Prediktor (X1) | IKP | Indeks Kualitas Pembangunan | Indeks |
| Prediktor (X2) | Kemiskinan | Persentase penduduk miskin | Persen |
| Prediktor (X3) | Rata-rata Lama Sekolah | Rata-rata lama sekolah | Tahun |
| Prediktor (X4) | Akses Sanitasi | Akses sanitasi layak | Persen |
| Prediktor (X5) | Akses Sarana Kesehatan | Akses sarana kesehatan | Unit |

## Struktur Repository

Susunan berikut merupakan struktur yang disarankan untuk repository:

```text
.
├── Data Wraggring NSC 2026.ipynb
├── NSC_Staria Data_2026.Rmd
├── NSC_Makalah_SD2026010000423.pdf
├── data/
│   ├── Data Semifinalis NSC 2026.xlsx
│   ├── list-coordinates-indonesian.csv
│   └── Persentase Penduduk Miskin (P0) Menurut Kabupaten_Kota, 2025.csv
└── output/
    ├── Data_GWR_2025_Kemiskinan.csv
    ├── Hasil_Koefisien_Lokal_GWR_Jawa_Sumatra.csv
    ├── Tabel_VIF.csv
    ├── Tabel_Model_Global.csv
    ├── Tabel_Diagnostik.csv
    ├── Tabel_Perbandingan_Kernel.csv
    ├── Tabel_Perbandingan_OLS_vs_GWR.csv
    └── *.png
```

Folder `data/` dan `output/` adalah susunan direktori yang disarankan. Sesuaikan nama dan lokasi file dengan data yang tersedia di repository Anda.

## Alur Analisis

### 1. Penyiapan Data dengan Python

Notebook `Data Wraggring NSC 2026.ipynb` menjalankan tahapan berikut:

1. Membaca data utama, data koordinat kabupaten/kota, dan data persentase penduduk miskin.
2. Membersihkan struktur data utama, termasuk meneruskan nama provinsi pada baris yang kosong.
3. Mengekstrak indikator tahunan 2022–2025.
4. Mengubah data ke format panel (*long format*).
5. Memfilter kabupaten/kota di Pulau Jawa dan Sumatra.
6. Memeriksa nilai hilang pada data tahun 2025.
7. Melakukan imputasi berbasis tren historis untuk nilai akses sanitasi tahun 2025 yang hilang, kemudian membatasi hasil imputasi pada rentang 0–100%.
8. Menstandarkan nama kabupaten/kota untuk keperluan penggabungan data.
9. Menggabungkan indikator, persentase penduduk miskin, dan koordinat geografis.
10. Menghapus observasi yang masih memiliki nilai kosong serta duplikasi kabupaten/kota, lalu mengekspor dataset akhir.

**Output utama:** `Data_GWR_2025_Kemiskinan.csv`.

### 2. Pemodelan GWR dengan R

Dokumen `NSC_Staria Data_2026.Rmd` memuat tahapan analisis:

1. Import data dan pembentukan objek spasial berdasarkan longitude dan latitude.
2. Statistik deskriptif variabel penelitian.
3. Peta sebaran AHH.
4. Pemeriksaan multikolinieritas menggunakan Variance Inflation Factor (VIF).
5. Estimasi model global OLS.
6. Uji diagnostik residual menggunakan Shapiro-Wilk dan Breusch-Pagan.
7. Pemilihan kernel GWR dengan membandingkan enam kombinasi:
   - Adaptive Gaussian
   - Adaptive Bisquare
   - Adaptive Exponential
   - Fixed Gaussian
   - Fixed Bisquare
   - Fixed Exponential
8. Estimasi model GWR menggunakan kernel dan bandwidth terpilih.
9. Ekstraksi koefisien lokal dan pengujian signifikansi parameter.
10. Pembuatan peta signifikansi, *local R-squared*, serta koefisien lokal.
11. Ekspor tabel dan visualisasi hasil analisis.

## Ringkasan Hasil dalam Makalah

Berdasarkan makalah yang disertakan:

- Rata-rata AHH pada 259 kabupaten/kota adalah **74,61 tahun**, dengan rentang **69,92–78,75 tahun**.
- Tidak ditemukan indikasi multikolinieritas berdasarkan kriteria VIF > 10.
- Model OLS memiliki **Adjusted R-squared 0,396**.
- Uji Shapiro-Wilk dan Breusch-Pagan masing-masing menghasilkan p-value **0,0005** dan **0,0006**.
- Model terpilih adalah GWR dengan **kernel Adaptive Bisquare** dan bandwidth **42 tetangga terdekat**.
- Model GWR menghasilkan **AICc 594,94**, **R-squared 0,878**, dan **Adjusted R-squared 0,810**.
- Rata-rata lama sekolah dan akses sanitasi cenderung memiliki koefisien lokal positif di sebagian besar wilayah. Pengaruh IKP, kemiskinan, dan akses sarana kesehatan menunjukkan variasi antarwilayah.

Perbandingan model yang dilaporkan dalam makalah:

| Model | AICc | Adjusted R-squared |
|---|---:|---:|
| Global (OLS) | 805,58 | 0,396 |
| GWR (Adaptive Bisquare) | 594,94 | 0,810 |

## Kebutuhan Perangkat dan Paket

### Python

Notebook menggunakan Python dengan paket:

- `pandas`
- `openpyxl` (untuk membaca file Excel)
- `re` dan `warnings` (modul bawaan Python)

Instalasi paket:

```bash
pip install pandas openpyxl
```

Notebook menggunakan direktori `/content/`, sehingga dapat dijalankan di Google Colab setelah file input diunggah ke direktori tersebut atau setelah path disesuaikan.

### R

Paket R yang digunakan dalam dokumen R Markdown:

- `GWmodel`
- `sp`
- `sf`
- `ggplot2`
- `maps`
- `viridis`
- `dplyr`
- `car`
- `lmtest`
- `knitr` dan `rmarkdown` untuk proses *rendering* dokumen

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

1. Siapkan tiga file input yang dibutuhkan:
   - `Data Semifinalis NSC 2026.xlsx`
   - `list-coordinates-indonesian.csv`
   - `Persentase Penduduk Miskin (P0) Menurut Kabupaten_Kota, 2025.csv`
2. Buka `Data Wraggring NSC 2026.ipynb` menggunakan Jupyter Notebook atau Google Colab.
3. Unggah file input dan sesuaikan path pada bagian pembacaan data jika diperlukan.
4. Jalankan seluruh cell secara berurutan.
5. Periksa hasil pemeriksaan missing values dan jumlah observasi.
6. Ambil file `Data_GWR_2025_Kemiskinan.csv` yang dihasilkan untuk tahap analisis R.

### B. Menjalankan Analisis R Markdown

1. Pastikan dataset hasil Python tersedia.
2. Buka `NSC_Staria Data_2026.Rmd` di RStudio.
3. Sesuaikan nilai `lokasi_file` agar menunjuk ke lokasi `Data_GWR_2025_Kemiskinan.csv`.
4. Sesuaikan `folder_output` pada bagian penyimpanan hasil.
5. Pastikan seluruh paket R telah terpasang.
6. Klik **Knit** untuk menghasilkan laporan HTML beserta tabel dan visualisasi.

## Output Analisis

Bergantung pada eksekusi kode dan direktori output yang digunakan, analisis R menghasilkan:

- Dataset koefisien lokal GWR.
- Tabel VIF.
- Tabel estimasi model OLS.
- Tabel uji diagnostik.
- Tabel perbandingan kernel.
- Tabel perbandingan OLS dan GWR.
- Peta sebaran AHH.
- Peta signifikansi variabel lokal.
- Peta *local R-squared*.
- Peta koefisien lokal masing-masing prediktor.

## Catatan Reproduksibilitas dan Pemeriksaan

Sebelum menjalankan ulang analisis atau menggunakan hasilnya untuk publikasi, perhatikan hal-hal berikut:

1. **Konsistensi nama variabel respons.** Makalah menggunakan `AHH` sebagai variabel respons, sedangkan notebook menamai salah satu kolom hasil ekstraksi sebagai `Indeks_Kesehatan`. Pastikan kolom tersebut memang indikator AHH dan ubah namanya menjadi `AHH` sebelum pemodelan jika sesuai dengan definisi data sumber.
2. **Kesesuaian kolom hasil notebook dan R Markdown.** R Markdown membutuhkan kolom `AHH`, `IKP`, `Kemiskinan`, `Rata_Lama_Sekolah`, `Akses_Sanitasi`, `Akses_Sarana_Kesehatan`, `Latitude`, dan `Longitude`. Pastikan seluruh nama tersebut tersedia dalam CSV hasil Python.
3. **Konsistensi wilayah.** Pastikan proses *merge* berdasarkan nama kabupaten/kota dan koordinat tidak menghilangkan wilayah yang seharusnya masuk dalam cakupan penelitian.
4. **Imputasi.** Periksa kembali nilai akses sanitasi hasil imputasi dan dokumentasikan wilayah yang mengalami imputasi.
5. **Pengujian signifikansi.** Samakan taraf signifikansi yang digunakan dalam interpretasi hasil. Makalah menggunakan α = 10%; periksa kembali kode dan narasi kesimpulan agar konsisten.
6. **Kernel dan bandwidth.** Pastikan kernel yang dilaporkan sebagai model terbaik benar-benar sesuai dengan hasil pencarian AICc pada data yang dijalankan.
7. **Path file.** Path pada notebook dan R Markdown perlu disesuaikan dengan struktur direktori masing-masing pengguna.

## Referensi Metode

- Anselin, L. (1988). *Spatial Econometrics: Methods and Models*. Kluwer Academic Publishers.
- Fotheringham, A. S., Brunsdon, C., & Charlton, M. (2002). *Geographically Weighted Regression: The Analysis of Spatially Varying Relationships*. Wiley.

## Kontributor

Silakan tambahkan nama anggota tim, afiliasi, dan informasi kontak pada bagian ini sesuai kebutuhan repository.

## Lisensi

Belum ditentukan. Tambahkan file `LICENSE` dan pilih lisensi yang sesuai sebelum mendistribusikan ulang kode maupun data.
"""
out=Path("/mnt/data/README.md")
out.write_text(readme, encoding="utf-8")
print(f"README created: {out} ({out.stat().st_size} bytes)")
