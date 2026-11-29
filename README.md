# Analisis Transaksi Keuangan dan Indikasi Rekening Penampung Judi Online 2026 (Excel)

## Tentang project ini

Project ini saya buat sebagai latihan belajar analisis data menggunakan Microsoft Excel. Saya mencoba mempelajari bagaimana data transaksi keuangan dapat diolah untuk melihat pola transaksi yang mencurigakan, khususnya yang berpotensi berkaitan dengan rekening penampung (money mule) judi online.

Dalam project ini saya menggunakan dataset sintetis sebanyak 10.000 akun yang menggambarkan aktivitas rekening pada bank konvensional, digital neo-bank, dan dompet digital.

Saya mencoba melakukan beberapa proses mulai dari melihat data mentah, membersihkan data, menggunakan berbagai rumus Excel, membuat perhitungan skor risiko, hingga menyajikan hasil analisis dalam bentuk dashboard dan insight sederhana.

Dalam pengerjaannya saya menggunakan bantuan AI Claude. Bahkan, sebagian besar proses pembuatan workbook, rumus, model analisis, dashboard, dan penjelasan dibantu AI melalui prompt yang saya susun.

Saya cukup tertarik melihat bagaimana AI sekarang bisa membantu menghasilkan analisis yang cukup detail dan terstruktur hanya melalui instruksi yang diberikan. Dari sini saya juga belajar bahwa hasil yang diberikan AI sangat dipengaruhi oleh bagaimana prompt dibuat.

Project ini saya bagikan sebagai **portfolio belajar**, bukan sebagai hasil analisis profesional atau sistem pendeteksi transaksi ilegal yang sebenarnya. Saya masih dalam tahap belajar dan ingin lebih memahami rumus serta logika analisis yang digunakan.

## File dalam repository

- `Analisis_AML_Rekening_Mule_Judol_2026.xlsx` — workbook Excel yang berisi data mentah, data bersih, model analisis AML, dashboard, dan dokumentasi rumus.

Repository ini sengaja hanya berisi file Excel dan README, sesuai tujuan project sebagai latihan analisis data menggunakan Microsoft Excel.

## Isi workbook

Workbook ini memiliki lima sheet yang saling terhubung:

1. **01_Data_Mentah** — berisi data awal sebanyak 10.000 akun dengan berbagai informasi seperti jenis institusi keuangan, usia pemilik, jumlah transaksi masuk dan keluar, nilai transaksi, aktivitas transaksi malam, pergantian perangkat, dan informasi lainnya.

2. **02_Data_Bersih** — berisi data yang sudah melalui proses pembersihan dan penyesuaian menggunakan beberapa rumus Excel. Sheet ini digunakan sebagai dasar untuk proses analisis selanjutnya.

3. **03_Model_Analisis_AML** — berisi proses perhitungan dan analisis berdasarkan beberapa indikator transaksi. Pada sheet ini terdapat perhitungan skor AML, klasifikasi tingkat risiko, pengelompokan akun, indikator anomali, serta prioritas peninjauan.

4. **04_Dashboard_Eksekutif** — berisi dashboard yang menampilkan ringkasan hasil analisis, KPI, grafik, dan beberapa temuan utama agar hasil pengolahan data lebih mudah dipahami.

5. **05_Kamus_Rumus_&_Cleaning** — berisi catatan proses data cleaning, pemeriksaan data, serta dokumentasi beberapa rumus Excel yang digunakan beserta penjelasan fungsinya.

## Hal yang saya pelajari

Dalam project ini saya mencoba mempelajari beberapa hal menggunakan Excel, antara lain:

- Melakukan pemeriksaan dan pembersihan data sebelum digunakan untuk analisis.
- Menggunakan TRIM dan CLEAN untuk membantu membersihkan data teks.
- Menggunakan IF, IFS, AND, dan OR untuk membuat kondisi dan pengelompokan data.
- Menggunakan COUNTIF dan COUNTIFS untuk menghitung data berdasarkan kriteria tertentu.
- Menggunakan SUMIFS dan AVERAGEIFS untuk menghitung total dan rata-rata berdasarkan kategori.
- Menggunakan INDEX dan MATCH untuk mencari dan mengambil informasi berdasarkan ID akun.
- Menggunakan LARGE dan MAXIFS untuk membantu proses pencarian nilai tertentu.
- Membuat perhitungan skor risiko berdasarkan beberapa indikator transaksi.
- Membuat pengelompokan akun berdasarkan tingkat risiko.
- Membuat dashboard untuk menampilkan ringkasan hasil analisis.
- Mencoba mengambil insight dari hasil perhitungan dan visualisasi data.

## Ringkasan temuan dari workbook

Berdasarkan angka yang ditampilkan pada workbook saat ini, terdapat beberapa hal yang menarik untuk dipelajari:

### 1. Terdapat 2.200 akun yang diklasifikasikan sebagai mule atau sindikat

Dari total 10.000 akun yang dianalisis, sebanyak 2.200 akun atau sekitar 22% masuk dalam kelompok klasifikasi mule/sindikat berdasarkan aturan yang digunakan dalam workbook.

Klasifikasi tersebut terdiri dari:

- Layering-Mule-Account: 378 akun.
- Direct-Gambling-Collector-Mule: 414 akun.
- Dormant-Takeover-Syndicate: 1.408 akun.

### 2. Digital Neo-Bank dan E-Wallet memiliki persentase klasifikasi mule/sindikat lebih tinggi dalam dataset

Berdasarkan pengelompokan jenis institusi keuangan, hasil yang ditampilkan adalah:

- Digital Neo-Bank: sekitar 33,6%.
- Major E-Wallet Provider: sekitar 33,1%.
- State-Owned Commercial Bank / BUMN: sekitar 15,6%.
- Private Tier-1 Bank: sekitar 13,3%.

Dari hasil tersebut terlihat adanya perbedaan persentase klasifikasi antarjenis institusi dalam dataset yang digunakan.

### 3. Rekening yang kembali aktif setelah dorman memiliki skor risiko rata-rata lebih tinggi

Pada kelompok KYC Dormant Reactivated terdapat 915 akun dengan rata-rata skor AML sekitar 58.

Sebanyak 710 akun atau sekitar 77,6% masuk dalam klasifikasi mule/sindikat berdasarkan model yang dibuat.

Hal ini menjadi salah satu pola yang menarik untuk dipelajari karena rekening yang lama tidak aktif kemudian kembali melakukan transaksi dapat menjadi salah satu indikator yang perlu diperhatikan.

### 4. Akun dengan status rekening jual-beli memiliki tingkat klasifikasi risiko yang tinggi

Pada kelompok Third-Party Acquired / Rekening Jual-Beli terdapat 1.265 akun.

Dalam dataset ini, seluruh akun pada kelompok tersebut masuk dalam klasifikasi mule/sindikat berdasarkan aturan yang digunakan. Sebanyak 1.079 akun juga masuk dalam kategori Prioritas LTKM.

### 5. Terdapat perbedaan pola transaksi antara akun mule/sindikat dan akun lainnya

Salah satu indikator yang digunakan adalah transaction passthrough, yaitu perbandingan dana keluar terhadap dana masuk.

Berdasarkan hasil perhitungan pada workbook:

- Rata-rata passthrough akun mule/sindikat sekitar 97,4%.
- Rata-rata passthrough akun lainnya sekitar 69,8%.

Perbedaan tersebut menunjukkan bahwa dalam dataset ini, kelompok mule/sindikat memiliki pola dana masuk dan keluar yang lebih mendekati nilai yang sama.

## Catatan dan batasan

- Dataset yang digunakan merupakan data sintetis atau data simulasi, bukan data transaksi nasabah dari bank asli.
- Angka dan hasil klasifikasi berasal dari parameter serta aturan yang dibuat dalam workbook.
- Hasil analisis tidak dapat dijadikan bukti bahwa suatu rekening benar-benar terlibat dalam aktivitas judi online atau tindak pidana lainnya.
- Model analisis ini masih berupa simulasi pembelajaran dan belum divalidasi menggunakan data transaksi nyata.
- Insight yang ditampilkan hanya berdasarkan data dan perhitungan yang tersedia dalam workbook.
- Sebagian besar proses pembuatan workbook dibantu oleh AI Claude. Saya membagikan project ini secara terbuka sebagai bagian dari proses belajar menggunakan Excel dan AI.

## Kesimpulan

Dari project ini saya belajar bahwa Microsoft Excel tidak hanya digunakan untuk membuat tabel atau menghitung data sederhana, tetapi juga bisa digunakan untuk melakukan pengolahan data, mencari pola, membuat perhitungan berdasarkan beberapa indikator, hingga menyajikan hasilnya dalam bentuk dashboard.

Saya juga mendapatkan pengalaman baru dalam menggunakan AI untuk membantu proses pembuatan project. Salah satu hal yang menarik bagi saya adalah bagaimana kualitas prompt dapat memengaruhi hasil yang diberikan oleh AI.

Ke depannya, saya ingin lebih memahami rumus dan logika analisis yang digunakan agar tidak hanya bergantung pada hasil AI, tetapi juga mampu memeriksa, mengembangkan, dan menjelaskan hasil analisis secara mandiri.
