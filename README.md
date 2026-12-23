# SITBI-KKM — Cinnamon Traceability

**Sistem Informasi Traceability dan Bisnis Industri Kulit Kayu Manis**  
Dokumentasi teknis dan panduan operasional aplikasi web untuk komoditas
Cassia/Cinnamon.

| Informasi           | Detail                      |
|:------------------- |:--------------------------- |
| Nama aplikasi       | SITBI-KKM                   |
| Versi aplikasi      | `v2.14.26-261222.30`        |
| Edisi               | MVP — Local Demo Mode       |
| Distribusi          | Single-file HTML            |
| Bahasa antarmuka    | Bahasa Indonesia            |
| Tipografi           | Plus Jakarta Sans dan Inter |
| Tanggal dokumentasi | 23 Desember 2026            |
| Pemegang hak cipta  | Salim Asfari                |

> **Status sistem:** Versi ini berjalan dalam **Local Demo Mode**.
> Aplikasi belum terhubung ke backend produksi atau database server.
> Data tersimpan di browser yang digunakan dan dataset bawaan ditujukan
> untuk demonstrasi serta pengujian alur kerja. Jangan menganggap data
> contoh sebagai catatan operasional perusahaan yang telah diverifikasi.

------------------------------------------------------------------------

## Daftar Isi

1. [Ringkasan Proyek](#1-ringkasan-proyek)
2. [Tujuan dan Ruang Lingkup](#2-tujuan-dan-ruang-lingkup)
3. [Fitur Aplikasi](#3-fitur-aplikasi)
4. [Alur Ketertelusuran](#4-alur-ketertelusuran)
5. [Peran Pengguna dan Modul](#5-peran-pengguna-dan-modul)
6. [Persyaratan Sistem](#6-persyaratan-sistem)
7. [Instalasi dan Menjalankan
   Aplikasi](#7-instalasi-dan-menjalankan-aplikasi)
8. [Akun Demo](#8-akun-demo)
9. [Panduan Operasional](#9-panduan-operasional)
10. [Manajemen Label QR dan
    Pencetakan](#10-manajemen-label-qr-dan-pencetakan)
11. [Struktur Data dan Relasi](#11-struktur-data-dan-relasi)
12. [Penyimpanan, Backup, dan
    Restore](#12-penyimpanan-backup-dan-restore)
13. [Teknologi dan Arsitektur](#13-teknologi-dan-arsitektur)
14. [Responsivitas dan
    Aksesibilitas](#14-responsivitas-dan-aksesibilitas)
15. [Keamanan, Privasi, dan Batasan](#15-keamanan-privasi-dan-batasan)
16. [Troubleshooting](#16-troubleshooting)
17. [Checklist Sebelum Produksi](#17-checklist-sebelum-produksi)
18. [Riwayat Versi](#18-riwayat-versi)
19. [Hak Cipta](#19-hak-cipta)

------------------------------------------------------------------------

## 1. Ringkasan Proyek

SITBI-KKM merupakan aplikasi web untuk mendokumentasikan dan menelusuri
perjalanan kulit kayu manis dari pemasok dan penerimaan bahan baku
hingga proses produksi, pemeriksaan mutu, identifikasi QR, dan
pengiriman.

Aplikasi menyediakan dua area penggunaan:

- **Portal publik:** halaman awal untuk mencari produk menggunakan token
  QR, ID kelompok produksi, atau kode produksi. Pengunjung juga dapat
  menggunakan kamera, mengunggah gambar QR apabila pembaca tersedia,
  atau memilih contoh simulasi.
- **Ruang kerja internal:** area login untuk mengelola data operasional
  sesuai peran pengguna, termasuk pemasok, penerimaan, produksi, QC,
  sertifikat, QR, pengiriman, analitik, serta backup dan pemulihan data.

### Prinsip desain

- Antarmuka menggunakan identitas visual earth-tone dengan aksen
  cinnamon brown, terracotta, dan warna netral.
- Tipografi menggunakan Plus Jakarta Sans untuk judul dan Inter untuk
  teks serta data.
- Layout responsif untuk desktop, tablet, dan smartphone.
- Informasi traceability disusun berdasarkan keterkaitan data, bukan
  sekadar tampilan kartu atau ringkasan.

## 2. Tujuan dan Ruang Lingkup

### 2.1 Tujuan

1. Menjaga keterhubungan informasi pemasok, asal bahan, penerimaan,
   kelompok produksi, proses, mutu, dan pengiriman.
2. Membantu staf mencatat aktivitas sesuai tanggung jawabnya.
3. Menyediakan ringkasan perjalanan produk yang dapat diakses melalui
   kode atau QR.
4. Mendukung pemantauan operasional dan analisis manajemen berdasarkan
   data yang tersedia.
5. Menstandarkan identitas batch dan label QR untuk kebutuhan
   penelusuran.

### 2.2 Ruang lingkup

Aplikasi mencakup:

- Master data produk, pemasok, asal bahan baku, pembeli, tujuan, dan
  periode pengiriman.
- Kontrak dan penerimaan lot.
- Persediaan lot dan alokasi material ke kelompok produksi.
- Riwayat tahapan proses produksi.
- Pemeriksaan QC, kode QC Pass, dan sertifikat COA.
- QR produk, label QR, dan portal traceability publik.
- Transaksi serta laporan pengiriman.
- Ringkasan pimpinan dan Business Intelligence deskriptif, prediktif,
  dan preskriptif.
- Ekspor/impor workbook Excel dan backup/restore JSON.

### 2.3 Fitur yang tidak termasuk

Modul **Nilai Tambah, biaya pemasok, Harga Pokok Produksi (HPP),
kalkulasi margin, dan analisis harga jual berbasis biaya** tidak
termasuk dalam ruang lingkup versi ini.

Menu referensi/harga dasar yang masih tersedia merupakan data referensi
produk/grade/periode. Menu tersebut bukan modul biaya pemasok, HPP, atau
analisis margin.

------------------------------------------------------------------------

## 3. Fitur Aplikasi

### 3.1 Portal publik dan pencarian traceability

Portal publik dapat digunakan tanpa login staf. Fitur yang tersedia:

- Pencarian menggunakan token QR.
- Pencarian menggunakan ID kelompok produksi, misalnya `BCH-0009`.
- Pencarian menggunakan kode produksi.
- Pemindaian QR melalui kamera browser yang didukung.
- Pemilihan QR contoh untuk simulasi.
- Unggah gambar QR apabila library pembaca `jsQR` tersedia pada runtime.
- Tampilan paspor produk dengan bagian identitas, asal bahan baku,
  proses produksi, mutu/COA, dan pengiriman yang terhubung.
- Tombol untuk memulai pencarian produk lain.
- Fitur cetak halaman paspor melalui dialog cetak browser.

Kelengkapan informasi paspor mengikuti data dan relasi yang benar-benar
tersedia. Jika suatu data belum dicatat atau belum terhubung, aplikasi
dapat menampilkan status belum tersedia.

### 3.2 Administrasi dan master data

- Pengelolaan akun pengguna internal.
- Pengaturan menu/hak akses per peran.
- Master produk, kategori, dan grade.
- Data pemasok dan wilayah asal.
- Referensi serta harga dasar.
- Parameter pemeriksaan mutu.
- Master pembeli, tujuan, dan periode pengiriman.

### 3.3 Pengadaan, penerimaan, dan gudang

- Pencatatan kontrak pemasok.
- Pencatatan kedatangan lot bahan baku, bahan kemas, dan bahan pembantu.
- Pencatatan kode lot pemasok dan dokumen traceability.
- Pemantauan lokasi dan status penyimpanan.
- Pemantauan saldo lot.
- Pencatatan pengeluaran material ke kelompok produksi.

### 3.4 Produksi

- Pembuatan kelompok produksi.
- Pengaitan lot penerimaan/material dengan kelompok produksi.
- Pencatatan urutan tahapan proses, tanggal, operator, suhu, kadar air,
  parameter pengukuran, dan catatan bioproses bila digunakan.
- Pencatatan kode produksi, jumlah hasil, tanggal kedaluwarsa, dan
  status produksi.
- Peninjauan riwayat kelompok produksi serta material yang digunakan.

### 3.5 Quality Control dan COA

- Pengelolaan parameter dan batas pemeriksaan.
- Pencatatan hasil QC bahan baku, bahan dalam proses, dan produk jadi.
- Penerbitan kode QC Pass jika hasil dinyatakan lulus.
- Pengaitan hasil pemeriksaan dengan kelompok produksi.
- Pencatatan sertifikat hasil pengujian / Certificate of Analysis (COA).
- Peninjauan riwayat mutu per kelompok produksi.

> Nilai QC pada dataset demo merupakan nilai simulasi. Batas pemeriksaan
> dan keputusan lulus/tidak lulus harus divalidasi dengan spesifikasi
> perusahaan, laboratorium, regulasi, dan persyaratan pembeli sebelum
> dipakai untuk keputusan operasional.

### 3.6 QR dan traceability

- Pembuatan token QR untuk kelompok produksi.
- Pengaturan status QR aktif/nonaktif.
- Pratinjau label QR.
- Cetak label terpilih atau beberapa label sekaligus.
- Unduh label QR dalam format PNG.
- Cetak pada lembar A4 dengan susunan hemat kertas.
- Cetak pada media label/roll dengan ukuran halaman khusus.
- Penelusuran hubungan QR dengan batch, produk, asal bahan baku, tanggal
  produksi, kedaluwarsa, dan kode produksi.

### 3.7 Pengiriman

- Pengelolaan data pembeli dan tujuan.
- Pengelolaan periode pengiriman.
- Pencatatan transaksi shipment.
- Pengaitan shipment dengan kelompok produksi dan QR.
- Laporan ringkas volume serta tujuan pengiriman.

### 3.8 Business Intelligence

Area pimpinan menyediakan:

- **Analisis deskriptif:** tinjauan historis data produksi, mutu, harga
  referensi, pengiriman, wilayah, dan pemasok.
- **Analisis prediktif:** proyeksi pada seri data yang didukung,
  menggunakan pendekatan statistik yang tersedia dan ukuran evaluasi
  jika dapat dihitung.
- **Analisis preskriptif:** aturan peninjauan, prioritas tindak lanjut,
  alasan, dan pihak yang perlu melakukan pemeriksaan.
- Ringkasan pimpinan untuk membantu peninjauan kinerja.

Hasil analitik merupakan alat bantu. Kualitas hasil bergantung pada
kelengkapan, konsistensi, dan periode data sumber.

------------------------------------------------------------------------

## 4. Alur Ketertelusuran

```text
Pemasok dan Asal Bahan
          │
          ▼
Kontrak dan Penerimaan Lot
          │
          ▼
Penyimpanan dan Pengeluaran Material
          │
          ▼
Kelompok Produksi / Batch
          │
          ▼
Tahapan Proses Pengolahan
          │
          ▼
Pemeriksaan QC dan Sertifikat COA
          │
          ▼
Kode QR dan Identitas Produk
          │
          ▼
Pengiriman dan Tujuan
          │
          ▼
Paspor Produk pada Portal Publik
```

### Lima tahapan yang ditampilkan di halaman awal

| Tahap | Nama                       | Informasi utama                                  |
| -----:|:-------------------------- |:------------------------------------------------ |
| 01    | Pemasok & Penerimaan       | Pemasok, asal bahan, kontrak, dan lot penerimaan |
| 02    | Kelompok Produksi          | Identitas batch dan alokasi material             |
| 03    | Proses Produksi            | Tahapan dan catatan pengolahan                   |
| 04    | Pemeriksaan Mutu           | Hasil pemeriksaan dan COA                        |
| 05    | Kode QR & Informasi Produk | Identitas produk dan riwayat traceability        |

**Prinsip penting:** QR hanya menjadi pintu masuk ke informasi yang
tercatat. QR tidak dengan sendirinya membuktikan keaslian, sertifikasi,
atau kebenaran data yang dimasukkan.

------------------------------------------------------------------------

## 5. Peran Pengguna dan Modul

Aplikasi menyediakan enam peran internal.

| Peran                   | Tanggung jawab                                                       | Modul utama            |
|:----------------------- |:-------------------------------------------------------------------- |:---------------------- |
| Administrator Sistem    | Konfigurasi pengguna, hak akses, master, QR, dan backup              | UC-01–05, UC-24, UC-44 |
| Petugas Gudang          | Pemasok, asal, kontrak, penerimaan, penyimpanan, pengeluaran lot     | UC-06–11, UC-14        |
| Petugas Produksi        | Kelompok produksi, proses, hasil, dan kedaluwarsa                    | UC-12–17               |
| Petugas Quality Control | Parameter, pemeriksaan, QC Pass, sertifikat, dan riwayat mutu        | UC-18–23               |
| Manajer Operasional     | Pembeli, tujuan, periode, transaksi, alokasi, dan laporan pengiriman | UC-25–31               |
| Direktur/Pimpinan       | Ringkasan dan analisis operasional                                   | UC-40–43               |

### Peta use case

| Kode     | Fungsi                                                                |
|:-------- |:--------------------------------------------------------------------- |
| UC-01    | Ringkasan Administrasi                                                |
| UC-02–03 | Pengguna dan hak akses                                                |
| UC-04–05 | Produk, grade, referensi, dan harga dasar                             |
| UC-06–11 | Ringkasan gudang, pemasok, asal, kontrak, penerimaan, dan kontrol lot |
| UC-12–17 | Ringkasan produksi, kelompok, proses, hasil, dan riwayat              |
| UC-18–23 | Ringkasan QC, parameter, pemeriksaan, QC Pass, COA, dan riwayat mutu  |
| UC-24    | Pengelolaan QR produk                                                 |
| UC-25–31 | Pengiriman, buyer, tujuan, periode, alokasi, dan laporan              |
| UC-32–39 | Portal publik dan paspor traceability                                 |
| UC-40–43 | Ringkasan pimpinan dan Business Intelligence                          |
| UC-44    | Backup dan restore JSON                                               |
| UC-46–47 | Fungsi pendukung proses produksi dan peninjauan parameter proses      |

Portal publik UC-32–39 tidak memerlukan akun staf.

### Batasan otorisasi

Pengaturan hak akses pada versi Local Demo Mode terutama mengendalikan
tampilan/menu di browser. Mekanisme ini bukan pengganti otorisasi server
dan tidak boleh dianggap sebagai pengamanan data produksi.

------------------------------------------------------------------------

## 6. Persyaratan Sistem

### 6.1 Perangkat lunak

- Google Chrome atau Microsoft Edge versi modern direkomendasikan.
- Browser harus mendukung HTML5, JavaScript modern, CSS Grid/Flexbox,
  Canvas, dan `localStorage`.
- Kamera memerlukan `navigator.mediaDevices.getUserMedia` pada secure
  context.
- Fitur impor workbook memerlukan API browser modern yang mendukung
  proses dekompresi.
- Koneksi internet diperlukan untuk memuat Google Fonts dan resource
  eksternal yang digunakan aplikasi.

### 6.2 Perangkat keras

- Komputer atau laptop untuk administrasi dan pencatatan data.
- Smartphone dengan kamera untuk pengujian QR.
- Printer A4 untuk cetak label pada kertas lembaran.
- Printer label/roll jika menggunakan media label khusus.
- Scanner QR atau kamera smartphone untuk uji pemindaian.

### 6.3 Ukuran layar

Antarmuka dirancang responsif untuk:

- Desktop/laptop.
- Tablet.
- Smartphone.

Untuk pencetakan label, gunakan pengaturan ukuran fisik pada bagian
[Manajemen Label QR dan
Pencetakan](#10-manajemen-label-qr-dan-pencetakan).

------------------------------------------------------------------------

## 7. Instalasi dan Menjalankan Aplikasi

### 7.1 File aplikasi

Distribusi aplikasi menggunakan satu file HTML:

```text
sitbi-kkm-v2.14.26-261222.30.html
```

Tidak diperlukan proses build, Node.js, package manager, atau instalasi
database untuk menjalankan Local Demo Mode.

### 7.2 Menjalankan langsung

1. Simpan file HTML di komputer.
2. Buka file menggunakan Chrome atau Edge.
3. Portal publik akan tampil.
4. Klik **Login** untuk membuka ruang kerja internal.
5. Gunakan akun demo sesuai peran.

### 7.3 Menjalankan melalui localhost

Cara ini direkomendasikan saat menguji fitur kamera dan perilaku
browser.

**Windows (PowerShell):**

```powershell
py -m http.server 8000
```

**macOS/Linux:**

```bash
python3 -m http.server 8000
```

Buka alamat berikut:

```text
http://localhost:8000/sitbi-kkm-v2.14.26-261222.30.html
```

Hentikan server dengan `Ctrl+C`.

Jika nama file atau port berbeda, sesuaikan URL.

------------------------------------------------------------------------

## 8. Akun Demo

Aplikasi menyediakan enam akun demo untuk pengujian peran.

| Peran                   | Username      | Password demo |
|:----------------------- |:------------- |:------------- |
| Administrator Sistem    | `admin`       | `sitbi123`    |
| Petugas Gudang          | `gudang`      | `sitbi123`    |
| Petugas Produksi        | `produksi`    | `sitbi123`    |
| Petugas Quality Control | `qc`          | `sitbi123`    |
| Manajer Operasional     | `operasional` | `sitbi123`    |
| Direktur/Pimpinan       | `direktur`    | `sitbi123`    |

**Peringatan:** Kredensial ini merupakan akun demonstrasi yang tertanam
pada aplikasi sisi klien. Jangan gunakan untuk akun perusahaan, jangan
gunakan ulang kata sandi ini, dan jangan membuka file demo kepada pihak
yang tidak berwenang jika data lokal telah diubah menjadi data sensitif.

------------------------------------------------------------------------

## 9. Panduan Operasional

### 9.1 Mencoba portal publik

1. Buka halaman awal SITBI-KKM.
2. Masukkan token QR, ID kelompok produksi, atau kode produksi.
3. Klik **Lacak Produk**.
4. Tinjau identitas produk dan tab informasi yang tersedia.
5. Gunakan **Cari produk lain** untuk memulai pencarian baru.

Kode contoh yang tersedia pada dropdown demo:

- `BCH-0009`
- `BCH-0027`
- `BCH-0020`
- `BCH-0011`

Contoh tersebut merupakan simulasi lokal, bukan bukti data produksi
live.

### 9.2 Memindai QR dengan kamera

1. Jalankan aplikasi melalui `https://` atau `http://localhost`.
2. Pilih fungsi kamera pada area pencarian.
3. Izinkan akses kamera pada browser.
4. Arahkan kamera ke QR hingga token terbaca.
5. Periksa hasil pencarian dan paspor produk.

Jika kamera tidak tersedia, gunakan pencarian manual.

### 9.3 Mengunggah gambar QR

1. Pilih tombol unggah gambar QR.
2. Pilih gambar dengan QR yang jelas dan tidak terpotong.
3. Browser akan mencoba membaca token melalui pembaca gambar yang
   tersedia.
4. Jika pembacaan tidak berhasil, gunakan kode/token manual.

Dukungan pembacaan gambar bergantung pada ketersediaan library `jsQR`
pada runtime.

### 9.4 Urutan kerja internal yang disarankan

1. Administrator meninjau master produk, pengguna, dan hak akses.
2. Gudang menyiapkan pemasok, asal, kontrak, dan penerimaan lot.
3. Gudang mencatat penyimpanan dan pengeluaran material.
4. Produksi membuat kelompok produksi dan mengaitkan material.
5. Produksi mencatat tahapan proses dan hasil.
6. QC mencatat pemeriksaan, keputusan, serta sertifikat COA.
7. Administrator membuat atau meninjau QR untuk kelompok produksi.
8. Manajer Operasional mencatat shipment dan alokasi batch.
9. Pimpinan meninjau ringkasan serta analisis yang tersedia.
10. Pengunjung melakukan pelacakan melalui portal publik.

### 9.5 Pengguna dan hak akses

Administrator Sistem dapat membuka modul **Kelola Pengguna** dan
**Kelola Hak Akses**. Perubahan pada Local Demo Mode tersimpan di
browser yang digunakan.

### 9.6 Reset dataset demo

Tombol **Reset Data Demo** tersedia pada ruang kerja Administrator
Sistem. Reset mengembalikan data dan konfigurasi demo ke snapshot awal.
Perubahan yang belum diekspor dapat hilang dan tidak dapat dipulihkan
melalui reset.

------------------------------------------------------------------------

## 10. Manajemen Label QR dan Pencetakan

Fitur label QR tersedia pada modul **Kelola QR Produk (UC-24)**.

### 10.1 Data yang ditampilkan pada label

Label dapat menampilkan:

- Logo dan identitas SITBI-KKM.
- Nama produk/grade.
- QR Code dengan latar putih.
- Batch ID.
- Asal bahan baku berdasarkan relasi material → penerimaan → wilayah
  asal.
- Tanggal produksi.
- Tanggal kedaluwarsa.
- Kode produksi.

Jika asal bahan baku belum terhubung melalui relasi data, label
menampilkan keterangan bahwa asal belum dicatat.

**Catatan tanggal:** Label menggunakan tanggal produksi dan tanggal
kedaluwarsa. Field tanggal panen tidak tersedia sebagai data khusus pada
skema versi ini, sehingga tanggal produksi tidak boleh dianggap sebagai
tanggal panen.

### 10.2 Preset ukuran label

| Preset        | Ukuran label | QR Code      | Quiet zone | Kapasitas A4 terkonfigurasi |
|:------------- | ------------:| ------------:| ----------:| ---------------------------:|
| Ritel / Pouch | 4 × 6 cm     | 2 × 2 cm     | 3 mm       | 16 label                    |
| Bulk / Karung | 7 × 10 cm    | 3,4 × 3,4 cm | 3 mm       | 8 label                     |
| Bulk besar    | 8 × 12 cm    | 4 × 4 cm     | 3 mm       | 4 label                     |
| Karton ekspor | 10 × 15 cm   | 4,6 × 4,6 cm | 3 mm       | 2 label                     |

Kapasitas tersebut merupakan susunan yang dikonfigurasi pada template A4
aplikasi. Hasil aktual dapat dipengaruhi margin non-cetak, driver, dan
kemampuan printer.

### 10.3 Mode cetak A4 hemat kertas

1. Buka **Kelola QR Produk**.
2. Pilih satu atau beberapa QR.
3. Tentukan preset ukuran label.
4. Pilih media **Kertas A4 · susun hemat**.
5. Tentukan jumlah salinan per kode QR, atau gunakan **Optimalkan 1
   lembar A4**.
6. Klik **Cetak label terpilih**.
7. Periksa jumlah label dan halaman pada pratinjau.
8. Cetak setelah memastikan skala dan orientasi benar.

Pengaturan A4 menggunakan:

- Margin area label sekitar 4 mm.
- Jarak antarsel label 1,8 mm.
- Grid otomatis sesuai preset.
- Rotasi 90° untuk preset yang memerlukannya agar susunan lebih efisien.
- Halaman tambahan jika jumlah label melebihi kapasitas satu lembar.

Rotasi hanya mengubah orientasi penempatan pada lembar A4. Ukuran fisik
label tidak berubah.

### 10.4 Optimalkan 1 lembar A4

Tombol **Optimalkan 1 lembar A4** membagi jumlah salinan pada QR yang
dipilih agar kapasitas satu lembar terisi jika jumlah QR terpilih tidak
melebihi kapasitas preset.

Contoh untuk preset Bulk (kapasitas 8) dan tiga QR terpilih:

| QR terpilih | Salinan     |
|:----------- | -----------:|
| BCH-0009    | 3           |
| BCH-0011    | 3           |
| BCH-0020    | 2           |
| **Total**   | **8 label** |

Jika jumlah QR terpilih melebihi kapasitas satu lembar, aplikasi
mencetak satu salinan per kode dan menambahkan halaman sesuai kebutuhan.

### 10.5 Mode kertas label / printer roll

Pilih media **Kertas label / printer roll** untuk membuat satu label per
halaman dengan dimensi sesuai preset.

- Ritel: 40 × 60 mm.
- Bulk: 70 × 100 mm.
- Bulk besar: 80 × 120 mm.
- Karton ekspor: 100 × 150 mm.

Pastikan ukuran media khusus pada driver printer sama dengan ukuran
preset. Jika driver tidak menyediakan ukuran tersebut, hasil cetak dapat
diskalakan atau terpotong.

### 10.6 Unduh PNG

Aksi **Unduh PNG** menghasilkan gambar label untuk satu QR dengan rasio
sesuai ukuran preset. Gunakan file PNG untuk alur cetak atau desain
lanjutan, tetapi pastikan ukuran fisik ditetapkan kembali saat dicetak.

### 10.7 Pengaturan dialog cetak

Untuk mempertahankan ukuran fisik:

- Pilih skala **100% / Actual size**.
- Nonaktifkan **Fit to page**, **Shrink to fit**, atau opsi sejenis.
- Pilih ukuran kertas yang benar.
- Untuk label berwarna, aktifkan **Background graphics** bila tersedia.
- Nonaktifkan header/footer browser jika muncul pada hasil cetak.
- Jangan mengubah skala setelah ukuran label ditetapkan.

### 10.8 Rekomendasi material

| Media                       | Rekomendasi                                                                 |
|:--------------------------- |:--------------------------------------------------------------------------- |
| Pouch/kemasan ritel         | PP, vinyl, atau Yupo dengan perekat yang sesuai permukaan                   |
| Karung goni/permukaan kasar | Hang tag dengan tali atau segel; hindari mengandalkan stiker biasa          |
| Karton ekspor               | Label tahan lembap dengan perekat yang sesuai kondisi gudang dan pengiriman |

QR dirancang hitam di atas putih dengan quiet zone 3 mm. Lakukan uji
cetak dan pemindaian pada kondisi pencahayaan serta jarak penggunaan
yang nyata sebelum produksi massal.

------------------------------------------------------------------------

## 11. Struktur Data dan Relasi

### 11.1 Penyimpanan

Data Local Demo Mode disimpan pada `localStorage` browser dengan key:

```text
sitbi-kkm-enterprise-v1
```

Penyimpanan terikat pada profil browser dan origin yang digunakan. Data
tidak otomatis tersinkronisasi ke perangkat atau browser lain.
Penghapusan data situs/browser dapat menghilangkan perubahan yang belum
dicadangkan.

### 11.2 Tabel data

Versi ini mengelola 25 tabel data.

| Kelompok                  | Tabel                                                                                                           |
|:------------------------- |:--------------------------------------------------------------------------------------------------------------- |
| Master                    | `products`, `suppliers`, `origins`, `buyers`, `destinations`, `shipmentPeriods`                                 |
| Pengadaan dan operasional | `contracts`, `receipts`, `batches`, `materials`, `processes`                                                    |
| Mutu dan identifikasi     | `qcCertificates`, `qcLotResults`, `batchQcLinks`, `qrCodes`, `qcParameters`                                     |
| Pengiriman                | `shipments`, `shipmentBatchLinks`                                                                               |
| Analitik dan referensi    | `supplierEvaluation`, `monthlyPrices`, `annualPrices`, `provinceProduction`, `districtProduction`, `basePrices` |
| Administrasi              | `systemUsers`                                                                                                   |

### 11.3 Relasi inti

- Kontrak mengacu pada pembeli.
- Penerimaan mengacu pada kontrak, pemasok, dan wilayah asal.
- Kelompok produksi mengacu pada master produk.
- Material menghubungkan kelompok produksi dengan lot penerimaan.
- Proses produksi mengacu pada kelompok produksi.
- Hasil QC dapat mengacu pada lot penerimaan atau kelompok produksi.
- Relasi QC menghubungkan hasil pemeriksaan dengan kelompok produksi.
- QR mengidentifikasi kelompok produksi.
- Shipment mengacu pada pembeli, tujuan, dan periode pengiriman.
- Alokasi shipment menghubungkan pengiriman dengan kelompok produksi dan
  QR.

### 11.4 Integritas data

Aplikasi menyediakan pemeriksaan primary key, unique key, dan foreign
key pada proses backup/restore serta ekspor/impor workbook. Pemeriksaan
tersebut membantu menjaga konsistensi data lokal, tetapi bukan pengganti
constraint database server.

------------------------------------------------------------------------

## 12. Penyimpanan, Backup, dan Restore

Aplikasi menyediakan dua jalur pemindahan/pencadangan data.

### 12.1 Ekspor dan impor Excel (.xlsx)

Buka menu **Ekspor / Impor Data Excel** pada ruang kerja internal.

**Ekspor:**

- Menghasilkan workbook Excel Open XML (`.xlsx`).
- Membuat satu worksheet untuk setiap tabel aplikasi dan worksheet
  petunjuk `_PETUNJUK`.
- Mempertahankan ID dan relasi data.
- Tidak menyertakan kolom kata sandi pengguna.
- Memvalidasi integritas data sebelum file dibuat.

**Impor:**

1. Gunakan workbook hasil ekspor SITBI-KKM.
2. Jangan mengubah nama worksheet atau baris header.
3. Pilih file `.xlsx`.
4. Tinjau preview, jumlah record, error, dan warning.
5. Lanjutkan hanya jika validasi sesuai.
6. Pastikan backup telah dibuat sebelum menerapkan impor.

Impor workbook mengganti tabel lokal aplikasi. Password pengguna yang
sudah ada dipertahankan berdasarkan `user_id`; password tidak dibaca
dari workbook.

### 12.2 Backup dan restore JSON

Buka modul **Cadangkan dan Pulihkan Data (UC-44)** sebagai Administrator
Sistem.

- Backup menghasilkan file `.json`.
- Backup mencakup tabel aplikasi, konfigurasi UI, dan metadata/catatan
  sumber.
- Password akun tidak disertakan dalam file backup.
- Restore memvalidasi format, primary key, unique key, dan relasi
  sebelum menerapkan data.
- Pemulihan mengganti data lokal setelah konfirmasi.

### 12.3 Praktik backup yang disarankan

- Ekspor sebelum impor workbook atau perubahan data besar.
- Simpan backup di lokasi terpisah dari komputer kerja.
- Gunakan nama file yang mencantumkan tanggal dan konteks.
- Batasi akses terhadap file backup karena dapat berisi data
  operasional.
- Uji proses restore menggunakan salinan demo sebelum mengandalkan
  prosedur untuk kebutuhan penting.

------------------------------------------------------------------------

## 13. Teknologi dan Arsitektur

### 13.1 Teknologi aplikasi

- HTML5 sebagai struktur halaman.
- CSS internal untuk tema, komponen, responsivitas, dan layout cetak.
- JavaScript native untuk interaksi, validasi, pengolahan data, QR,
  analitik, dan ekspor/impor.
- `localStorage` untuk persistensi dataset demo.
- Canvas/SVG untuk elemen visual dan pembuatan aset QR.
- Plus Jakarta Sans dan Inter melalui Google Fonts dengan fallback font
  sistem.

### 13.2 Mode aplikasi saat ini

Konfigurasi kode saat ini menetapkan:

```js
const APP_MODE = 'demo';
const BACKEND_INTEGRATION_READY = false;
```

Aplikasi juga memiliki fondasi `BackendRepository` dan daftar endpoint
sebagai persiapan integrasi. Keberadaan fondasi tersebut tidak berarti
backend telah tersedia atau aktif.

Jangan mengubah status integrasi menjadi aktif sebelum backend,
database, autentikasi, kontrak API, transaksi, dan pengujian keamanan
benar-benar disiapkan.

### 13.3 Sumber daya eksternal

- Google Fonts digunakan untuk font Plus Jakarta Sans dan Inter.
- Pustaka QR digunakan untuk menghasilkan QR.
- Pembacaan gambar QR bergantung pada ketersediaan `jsQR`.
- Fitur impor workbook menggunakan kemampuan browser modern untuk
  membaca struktur file terkompresi.

Jika koneksi internet atau resource eksternal tidak tersedia, sebagian
fungsi yang bergantung pada library tersebut dapat gagal atau
menggunakan fallback.

------------------------------------------------------------------------

## 14. Responsivitas dan Aksesibilitas

Antarmuka memiliki aturan layout untuk desktop, tablet, dan smartphone.

Prinsip implementasi:

- Navigasi internal berubah menjadi drawer pada layar yang lebih sempit.
- Form dan kartu menyesuaikan lebar layar.
- Landing page menggunakan layout mobile yang lebih ringkas.
- Kartu proses menyesuaikan jumlah kolom berdasarkan breakpoint.
- Area tombol dan input dirancang agar dapat digunakan melalui sentuhan.
- Tabel menggunakan pembungkus responsif untuk mencegah overflow
  horizontal.
- Label form dan teks bantuan digunakan untuk memperjelas input.

Untuk pengujian, periksa halaman pada lebar 320 px, 390 px, 768 px, dan
desktop. Hasil aktual dapat berbeda karena browser, zoom, font yang
dimuat, dan ukuran viewport.

------------------------------------------------------------------------

## 15. Keamanan, Privasi, dan Batasan

### 15.1 Batasan keamanan Local Demo Mode

1. **Belum ada backend produksi.** Data hanya tersimpan pada browser
   lokal.
2. **Kredensial demo tertanam pada HTML.** Siapa pun yang memperoleh
   file dapat memeriksanya.
3. **localStorage tidak dienkripsi oleh aplikasi.** Pengguna yang
   memiliki akses ke profil browser dapat mengakses data tersimpan.
4. **Hak akses berada di sisi klien.** Pengaturan menu tidak memberikan
   perlindungan server.
5. **Tidak ada sinkronisasi lintas perangkat.** Setiap browser/origin
   memiliki penyimpanan sendiri.
6. **Dataset demo bukan sumber live.** Data pemasok, hasil QC,
   transaksi, harga, dan shipment harus diverifikasi sebelum dipakai.
7. **QR tidak memverifikasi kebenaran sumber data.** QR hanya
   menghubungkan pengguna ke informasi yang tersimpan.
8. **Backup harus dilindungi.** File JSON dan XLSX dapat memuat data
   operasional.

### 15.2 Validasi mutu dan traceability

- Validasi identitas pemasok, asal, lot, dan kelompok produksi.
- Pastikan setiap material terhubung ke lot penerimaan yang benar.
- Periksa konsistensi tanggal produksi dan kedaluwarsa.
- Validasi hasil QC dan COA dengan dokumen laboratorium.
- Periksa QR mengarah ke kelompok produksi yang benar.
- Pastikan shipment terhubung ke batch yang benar.
- Jangan menampilkan informasi yang belum diverifikasi sebagai fakta
  tersertifikasi.

### 15.3 Prasyarat sebelum deployment produksi

Sebelum digunakan untuk data perusahaan atau dibuka ke internet,
setidaknya diperlukan:

- Backend API dan database terkelola.
- Autentikasi server dengan hashing password yang kuat.
- Session management dan otorisasi server per role.
- Validasi input di server dan audit log.
- HTTPS dan pengelolaan secret di sisi server.
- Constraint database, transaksi, serta penanganan konkurensi.
- Backup server terjadwal dan prosedur disaster recovery.
- Pengujian keamanan, privasi, integritas relasi, dan pemulihan.
- Penggantian seluruh akun demo.
- Verifikasi seluruh data awal dan parameter QC.
- Pengujian pemindaian QR serta cetak fisik di perangkat yang akan
  digunakan.

------------------------------------------------------------------------

## 16. Troubleshooting

| Gejala                               | Kemungkinan penyebab                                                     | Penanganan                                                                |
|:------------------------------------ |:------------------------------------------------------------------------ |:------------------------------------------------------------------------- |
| Perubahan data hilang                | Browser/site data dibersihkan atau origin berbeda                        | Gunakan browser dan origin yang sama; ekspor backup secara berkala.       |
| Login gagal                          | Username/password tidak sesuai atau akun nonaktif                        | Periksa peran dan gunakan akun demo yang sesuai.                          |
| Kamera tidak aktif                   | Bukan secure context, izin ditolak, atau perangkat tidak memiliki kamera | Gunakan HTTPS/localhost dan izinkan akses kamera.                         |
| QR kamera tidak terbaca              | Fokus kamera, cahaya, ukuran, atau kualitas cetak kurang baik            | Gunakan kamera belakang, dekatkan QR, dan hindari pantulan.               |
| QR dari gambar gagal                 | Gambar buram atau library pembaca tidak tersedia                         | Gunakan gambar lebih jelas atau masukkan token secara manual.             |
| Produk tidak ditemukan               | Token, batch ID, atau production code tidak cocok                        | Periksa ejaan dan gunakan contoh demo untuk uji awal.                     |
| QR tidak dapat dibuat                | Library QR tidak termuat                                                 | Periksa koneksi/resource browser dan muat ulang aplikasi.                 |
| Pop-up pratinjau cetak tidak terbuka | Browser memblokir jendela baru                                           | Izinkan pop-up untuk file/situs lokal, lalu ulangi aksi.                  |
| Label terpotong                      | Ukuran media atau skala cetak tidak sesuai                               | Pilih ukuran kertas yang benar dan gunakan 100% / Actual size.            |
| Label terlalu kecil/besar            | Opsi Fit to page atau scaling driver aktif                               | Nonaktifkan scaling otomatis dan uji dengan penggaris.                    |
| Warna header tidak tercetak          | Background graphics dimatikan                                            | Aktifkan Background graphics pada dialog cetak.                           |
| Jumlah label A4 tidak sesuai         | Preset, margin printer, atau ukuran media berbeda                        | Periksa preset dan lakukan uji cetak sebelum produksi.                    |
| Impor Excel ditolak                  | Nama sheet/header berubah atau relasi tidak valid                        | Gunakan workbook ekspor SITBI-KKM dan perbaiki validasi.                  |
| Font berbeda                         | Google Fonts tidak dapat diakses                                         | Periksa koneksi internet; fallback font akan digunakan.                   |
| Halaman tidak merespons              | Error JavaScript atau storage penuh                                      | Muat ulang, periksa Console browser, dan backup data jika masih tersedia. |

------------------------------------------------------------------------

## 17. Checklist Sebelum Produksi

### Data dan proses

- [ ] Master produk dan grade sudah diverifikasi.
- [ ] Data pemasok dan wilayah asal sudah diverifikasi.
- [ ] Kontrak dan penerimaan lot sudah sesuai dokumen.
- [ ] Alokasi material ke kelompok produksi sudah benar.
- [ ] Riwayat proses telah ditinjau.
- [ ] Parameter QC dan COA telah disetujui pihak berwenang.
- [ ] Tanggal produksi dan kedaluwarsa sudah benar.
- [ ] QR terhubung ke batch yang benar.
- [ ] Shipment terhubung ke batch dan tujuan yang benar.

### Label dan pencetakan

- [ ] Preset label sesuai media yang digunakan.
- [ ] Ukuran QR dan quiet zone dipertahankan.
- [ ] Uji cetak dilakukan pada skala 100%.
- [ ] Tidak ada Fit to page atau Shrink to fit.
- [ ] QR berhasil dipindai pada label hasil cetak.
- [ ] Material label sesuai kondisi penyimpanan dan pengiriman.
- [ ] Hasil cetak telah disetujui sebelum produksi massal.

### Infrastruktur dan keamanan

- [ ] Backend dan database produksi tersedia.
- [ ] Autentikasi dan otorisasi server diterapkan.
- [ ] Kredensial demo dihapus/diganti.
- [ ] HTTPS aktif.
- [ ] Audit log dan backup server tersedia.
- [ ] Restore telah diuji.
- [ ] Uji keamanan dan kompatibilitas selesai.

**Penting:** File HTML versi ini masih merupakan MVP Local Demo Mode.
Checklist di atas harus dipenuhi sebelum aplikasi dianggap siap untuk
operasional produksi.

------------------------------------------------------------------------

## 18. Riwayat Versi

### v2.14.26 — build `261222.30`

Penyempurnaan pada versi ini meliputi:

- Penyegaran landing page dengan identitas visual cinnamon/earth-tone.
- Penyempurnaan tipografi Plus Jakarta Sans dan Inter.
- Penyesuaian layout desktop, tablet, dan smartphone.
- Penyempurnaan portal publik, pencarian, dan pilihan contoh demo.
- Penataan ulang informasi paspor produk dan panel sertifikat mutu.
- Penyempurnaan pengelolaan QR dan desain label.
- Preset label ritel, bulk, bulk besar, dan karton ekspor.
- Quiet zone QR putih sebesar 3 mm pada preset label.
- Informasi asal bahan baku dari relasi material, penerimaan, dan
  wilayah asal.
- Mode cetak A4 dengan grid hemat kertas dan rotasi label pada preset
  tertentu.
- Optimasi jumlah salinan untuk mengisi satu lembar A4.
- Mode media label/roll dengan halaman sesuai ukuran label.
- Unduh label QR dalam format PNG.
- Penghapusan ruang lingkup modul nilai tambah, biaya pemasok, HPP, dan
  analisis margin.
- Mempertahankan alur kerja gudang, produksi, QC, COA, pengiriman,
  analitik, serta backup/restore.

------------------------------------------------------------------------

## 19. Hak Cipta

Copyright © 2026 **Salim Asfari**. All rights reserved.

SITBI-KKM application source code, interface design, and associated
materials are protected materials. They may not be reproduced or
redistributed without prior written permission from the copyright
holder, except where separately authorized.

------------------------------------------------------------------------

**Akhir dokumentasi — SITBI-KKM `v2.14.26-261222.30`**
