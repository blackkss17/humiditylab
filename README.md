# HumidityLab: Sistem Kalibrasi Sensor Kelembapan

Dasbor web untuk mengkalibrasi sensor kelembapan dengan metode **cubic spline** dan interpolasi, memvalidasi errornya terhadap data referensi, dan menyusun draf laporan.

- **Demo:** https://namamu.github.io/humiditylab *(ganti `namamu` dengan username GitHub)*
- **Bidang:** Instrumentasi & Sensor
- **Mata kuliah:** Metode Numerik, Politeknik Elektronika Negeri Surabaya (PENS)

## Pengembang

| | |
|---|---|
| Nama | Bima Luthfi Al Lafadh Hazz |
| NRP | 2125600122 |
| Kelas | 2D4 ELKA E |

## Latar belakang

Sensor kelembapan murah seperti SHT31 sering membaca kelembapan meleset dari nilai sebenarnya, dan kesalahannya tidak selalu linear. HumidityLab membangun kurva koreksi dari pasangan data (pembacaan sensor, nilai referensi) sehingga pembacaan sensor bisa diubah menjadi nilai yang lebih mendekati kenyataan.

- **Input:** pembacaan sensor (%RH)
- **Output:** %RH terkalibrasi
- **Batas operasi:** 35 sampai 85 %RH (mengikuti rentang titik kalibrasi)
- **Toleransi:** ±2 %RH (akurasi tipikal datasheet SHT31)

## Fitur (menu dasbor)

1. **Overview**: deskripsi, panduan penggunaan, dan dasar teori.
2. **Data Management**: input tabel atau impor CSV, pengaturan sensor, batas operasi, dan toleransi.
3. **Numerical Computation**: koefisien natural cubic spline per interval dan kalkulator kalibrasi.
4. **Visualization**: kurva kalibrasi (spline, linear, garis ideal) dan grafik residual.
5. **Evaluation**: RMSE, MAE, error maksimum, bias, dan validasi leave-one-out untuk sensor mentah, linear, spline, dan polinomial derajat 2.
6. **Engineering Interpretation**: kesimpulan teknis otomatis dari hasil.
7. **Report**: draf laporan Markdown, bisa diunduh atau dicetak ke PDF.

## Metode

- **Natural cubic spline** (S″ = 0 di kedua ujung). Di tiap interval: `S(x) = a + b(x − xᵢ) + c(x − xᵢ)² + d(x − xᵢ)³`. Turunan kedua dicari dari sistem tridiagonal dengan algoritma Thomas.
- **Pembanding:** interpolasi linear dan polynomial fitting derajat 2 (least squares).
- **Validasi:** leave-one-out cross validation, karena spline melewati semua titik data sehingga error di titik latih selalu nol.

## Sumber data

Dataset publik (lisensi CC BY 4.0):

> Ozan, K. *Experimental Data for Performance Evaluation of Seven Low-Cost Humidity and Temperature Sensors in Enclosed Calibration Systems.* Mendeley Data. DOI: [10.17632/rkv6y5sk3h.1](https://data.mendeley.com/datasets/rkv6y5sk3h/1)

Kalibrasi memakai empat larutan garam jenuh pada 25 °C sebagai referensi (nilai nominal dari README dataset), dengan sensor **SHT31**.

### Pengolahan data

1. Tiap garam diuji tiga kali (tiga sheet, masing-masing 8.640 data, interval 10 detik).
2. Pada tiap sheet diambil rata-rata kolom SHT31 untuk **360 data terakhir (1 jam terakhir)**, karena nilai sensor masih menurun pelan sepanjang rekaman.
3. Ketiga ulangan dirata-ratakan menjadi satu angka per garam.

Aturan ini adalah pilihan sendiri, bukan aturan resmi penulis dataset.

| Garam | Pembacaan sensor (%RH) | Referensi (%RH) |
|---|---|---|
| MgCl₂ | 35,00 | 33,1 |
| NaCl | 69,46 | 75,3 |
| KCl | 76,33 | 84,3 |
| K₂SO₄ | 85,36 | 97,3 |

## Hasil ringkas (validasi leave-one-out)

| Metrik (%RH) | Sensor mentah | Linear | Polinomial deg-2 | Cubic spline |
|---|---|---|---|---|
| RMSE | 7,81 | 0,50 | 0,39 | 0,36 |
| Error maksimum | 11,94 | 0,51 | 0,45 | 0,38 |

Contoh verifikasi manual (interval [35; 69,46], t = 20): S(55) = 33,100 + 1,2002(20) + 0,000021(20³) ≈ 57,27, sama dengan kalkulator web.

## Keterbatasan

- Hanya 4 titik kalibrasi, sehingga leave-one-out hanya menguji 2 titik (NaCl dan KCl).
- Nilai sensor masih turun pelan di akhir rekaman 24 jam, jadi data belum benar-benar seimbang.
- Referensi nominal berlaku pada 25 °C, sedangkan suhu wadah sekitar 26 °C.
- Kalibrasi hanya berlaku untuk pembacaan sensor 35 sampai 85 %RH. Di luar rentang itu spline mengekstrapolasi dan tidak andal.

## Cara menggunakan (untuk dosen atau pengguna lain)

Saat dibuka, web sudah berisi empat titik kalibrasi dari dataset di atas, jadi langsung bisa dicoba tanpa mengisi apa pun.

1. **Numerical Computation:** ketik pembacaan sensor (antara 35 dan 85 %RH) di kalkulator, lalu lihat hasil terkalibrasi spline dan linear.
2. **Visualization** dan **Evaluation:** lihat kurva, residual, dan tabel error.
3. **Memakai data sendiri:** buka **Data Management**, klik **Kosongkan**, lalu isi tabel atau tempel CSV dua kolom (`pembacaan_sensor,referensi`, pemisah desimal titik). Minimal 3 titik, idealnya 4 atau lebih. Tombol **Muat data dataset Mendeley** mengembalikan data awal.
4. **Report:** unduh draf laporan atau cetak ke PDF.

## Cara menjalankan

Web ini satu file HTML tanpa dependensi.

1. Unduh `index.html` (atau `humiditylab.html`).
2. Buka dengan browser (Chrome, Edge, atau Firefox). Tidak perlu internet atau instalasi.
3. Data tidak tersimpan setelah halaman ditutup. Simpan CSV atau unduh laporan sebelum keluar.

## Referensi

1. Ozan, K. Mendeley Data, DOI 10.17632/rkv6y5sk3h.1.
2. Sensirion AG. Datasheet SHT3x-DIS Humidity and Temperature Sensor. https://sensirion.com/products/catalog/SHT31-DIS-B
3. Materi kuliah Metode Numerik #7: Interpolasi dan Aproksimasi (Linear, Cubic Spline, Polynomial Fitting).
