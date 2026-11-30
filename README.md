# Kos Management System

**Sistem Reservasi dan Pengelolaan Manajemen Kos-Kosan**
Tema 8, Ujian Akhir Semester Pemrograman Berorientasi Objek (SYS61516), Semester Gasal 2026/2027

## Identitas Kelompok

| Kelompok | Kelas |
|---|---|
| [09] | [3C] |

| No | Nama | NIM |
|---|---|---|
| 1 | [Muhammad Tammam Alkhairi] | [2510631250039] |
| 2 | [Cep Wildan Yanfa] | [2510631250057] |

Dosen pengampu: Taufik Ridwan
Program Studi S1 Sistem Informasi, Fakultas Ilmu Komputer, Universitas Singaperbangsa Karawang

## Deskripsi Aplikasi

Kos Management System adalah aplikasi desktop berbasis Java Swing yang menyimpan data kos di MySQL. Pemilik kos mengelola kamar, penghuni, sewa, tagihan, dan pembayaran dari satu aplikasi. Aplikasi menghitung biaya kamar sesuai jenisnya (AC, Non-AC, Ensuite), mengubah status kamar saat sewa dimulai atau berakhir, dan menampilkan laporan tunggakan.

Fitur utama:

- **Dashboard**: tingkat hunian, kamar kosong, tagihan menunggak, kartu tiap jenis kamar dengan foto, dan daftar tagihan yang perlu ditagih.
- **Data Kamar**: tambah, ubah, hapus, dan cari kamar, lengkap dengan foto jenis kamar.
- **Data Penghuni**: tambah, ubah, hapus, dan cari penghuni.
- **Transaksi Sewa**: mulai dan akhiri sewa bulanan atau harian.
- **Tagihan dan Pembayaran**: tagihan bulanan atau harian, pembayaran penuh atau cicilan, riwayat pembayaran.
- **Laporan Tunggakan**: filter tanggal acuan dan kamar, cetak, dan ekspor CSV.

Penerapan PBO: hierarki `Kamar` (abstract) dengan `KamarAC`, `KamarNonAC`, dan `KamarEnsuite` memperlihatkan Encapsulation, Inheritance, Abstraction, dan Polymorphism. Detailnya ada di laporan (`docs/`).

## Kebutuhan Sistem

| Komponen | Kebutuhan |
|---|---|
| JDK | Java 17 atau lebih baru (diuji dengan OpenJDK 21, kompilasi `--release 17`) |
| DBMS | MySQL atau MariaDB, misalnya dari XAMPP (diuji dengan MariaDB 10.11) |
| Driver JDBC | MySQL Connector/J 26.10.0 (sudah ada di folder `lib` dan `release/lib`) |
| Layar | Minimal 1040 x 680 piksel |

## Langkah Menjalankan

### 1. Siapkan basis data

1. Jalankan MySQL (di XAMPP, klik **Start** pada MySQL).
2. Impor `database/db_kos.sql` melalui phpMyAdmin atau perintah berikut:

   ```bash
   mysql -u root < database/db_kos.sql
   ```

3. Koneksi bawaan memakai user `root` tanpa password pada `localhost:3306`. Bila akun MySQL berbeda, ubah `USER` dan `PASSWORD` di `src/id/kos/database/KoneksiDatabase.java`.

### 2. Jalankan dari berkas JAR

Buka terminal di folder `release`. Folder `lib` harus berada di samping berkas JAR.

```bash
java -jar KosManagementSystem.jar
```

### 3. Atau jalankan dari kode sumber

Jalankan dari folder utama repositori supaya folder `images` terbaca.

Windows:

```bat
javac -encoding UTF-8 -cp "lib\mysql-connector-j-26.10.0.jar" -d out src\Main.java src\id\kos\model\*.java src\id\kos\util\*.java src\id\kos\collection\*.java src\id\kos\database\*.java src\id\kos\dao\*.java src\id\kos\view\*.java
java -cp "out;lib\mysql-connector-j-26.10.0.jar" Main
```

Linux atau macOS:

```bash
javac -encoding UTF-8 -cp "lib/mysql-connector-j-26.10.0.jar" -d out src/Main.java src/id/kos/*/*.java
java -cp "out:lib/mysql-connector-j-26.10.0.jar" Main
```

Di IDE, tambahkan `src` sebagai source folder dan JAR di `lib` sebagai library, lalu jalankan `Main.java` dengan working directory di folder utama repositori.

### Font (opsional)

Aplikasi memakai font Manrope bila berkas `Manrope-Regular.ttf` dan `Manrope-Bold.ttf` ada di folder `fonts`. Tanpa berkas itu, aplikasi memakai font sistem.

## Struktur Repositori

```text
|-- README.md
|-- src/            kode sumber Java (package id.kos.model, collection, database, dao, util, view)
|-- database/       db_kos.sql (struktur tabel dan data awal)
|-- docs/           laporan akhir (PDF dan DOCX) dan gambar class diagram
|-- release/        KosManagementSystem.jar dan lib/ (runnable JAR)
|-- images/         foto jenis kamar
`-- lib/            driver JDBC untuk kompilasi dari kode sumber
```

## Pengujian

Pengujian Black-Box mencakup 49 skenario (Create, Read, Update, Delete, pencarian, input tidak valid, transaksi sewa dan pembayaran, laporan tunggakan). Seluruh skenario berhasil. Tabel hasilnya ada di Bab IV laporan (`docs/Laporan_Akhir_UAS_PBO_Kos.pdf`).
