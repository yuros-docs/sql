---
date: 2026-12-28T09:30:00+07:00
title: "MySQL Functions: String Functions (ASCII hingga UPPER)"
group: "MySQL"
sorts: 33
terms: "programming"
owner: Muhamad Rayhan Athallah
description: "Dokumentasi lengkap mengenai fungsi-fungsi manipulasi string pada MySQL mulai dari ASCII hingga UPPER beserta contoh penggunaan dan kompatibilitasnya."
---

## General

**MySQL String Functions** adalah kumpulan fungsi bawaan (*built-in functions*) di dalam sistem manajemen basis data relasional MySQL yang digunakan untuk memanipulasi, memformat, mencari, mengekstrak, dan menganalisis data bertipe teks atau string (seperti `CHAR`, `VARCHAR`, `TEXT`).

Fungsi-fungsi ini dieksekusi langsung di sisi server database (dalam query `SELECT`, `WHERE`, `UPDATE`, `INSERT`, dan lainnya) sehingga memudahkan pengolahan data secara efisien tanpa harus selalu memprosesnya di lapisan aplikasi (*application layer*). Materi ini mencakup seluruh fungsi string utama secara alfabetis dari `ASCII()` hingga `UPPER()` berdasarkan referensi standar MySQL.

## Attribute

Berikut adalah daftar fungsi string MySQL beserta atribut parameter/deskripsi singkatnya:

* **`ASCII(str)`**: Mengembalikan nilai numerik kode ASCII dari karakter paling kiri sebuah string.
* **`CHAR_LENGTH(str)` / `CHARACTER_LENGTH(str)`**: Mengembalikan panjang string dalam satuan karakter.
* **`CONCAT(str1, str2, ...)`**: Menggabungkan dua atau lebih ekspresi string menjadi satu string.
* **`CONCAT_WS(separator, str1, str2, ...)`**: Menggabungkan dua atau lebih string dengan karakter pemisah (*separator*) tertentu di antaranya.
* **`FIELD(str, str1, str2, ...)`**: Mengembalikan posisi indeks sebuah nilai di dalam daftar nilai yang diberikan (dimulai dari 1).
* **`FIND_IN_SET(str, strlist)`**: Mengembalikan posisi sebuah string di dalam daftar string yang dipisahkan koma.
* **`FORMAT(number, decimals)`**: Memformat angka menjadi format `#,###,###.##` dengan pembulatan ke jumlah angka desimal tertentu.
* **`INSERT(str, pos, len, newstr)`**: Menyisipkan string baru ke dalam string lain pada posisi tertentu dengan mengganti sejumlah karakter.
* **`INSTR(str, substr)`**: Mengembalikan posisi kemunculan pertama dari substring di dalam sebuah string.
* **`LCASE(str)` / `LOWER(str)`**: Mengubah seluruh karakter dalam string menjadi huruf kecil.
* **`LEFT(str, len)`**: Mengekstrak sejumlah karakter tertentu dari sisi kiri sebuah string.
* **`LENGTH(str)`**: Mengembalikan panjang string dalam satuan *byte*.
* **`LOCATE(substr, str, [pos])`**: Mengembalikan posisi kemunculan pertama substring dalam string (opsional mulai dari posisi `pos`).
* **`LPAD(str, len, padstr)`**: Menambahkan karakter pengisi (*padding*) di sisi kiri string hingga mencapai panjang tertentu.
* **`LTRIM(str)`**: Menghapus spasi di bagian depan (kiri) sebuah string.
* **`MID(str, start, [len])`**: Mengekstrak substring dari string mulai dari posisi tertentu (sinonim dari `SUBSTR()`).
* **`POSITION(substr IN str)`**: Mengembalikan posisi kemunculan pertama substring dalam sebuah string.
* **`REPEAT(str, count)`**: Mengulang sebuah string sebanyak jumlah yang ditentukan.
* **`REPLACE(str, from_str, to_str)`**: Mengganti semua kemunculan substring tertentu dengan substring baru.
* **`REVERSE(str)`**: Membalik urutan karakter dalam sebuah string.
* **`RIGHT(str, len)`**: Mengekstrak sejumlah karakter tertentu dari sisi kanan sebuah string.
* **`RPAD(str, len, padstr)`**: Menambahkan karakter pengisi (*padding*) di sisi kanan string hingga mencapai panjang tertentu.
* **`RTRIM(str)`**: Menghapus spasi di bagian belakang (kanan) sebuah string.
* **`SPACE(count)`**: Mengembalikan string yang berisi sejumlah spasi.
* **`STRCMP(expr1, expr2)`**: Membandingkan dua string (mengembalikan `0` jika sama, `-1` jika string pertama lebih kecil, `1` jika lebih besar).
* **`SUBSTR(str, pos, [len])` / `SUBSTRING(str, pos, [len])`**: Mengekstrak sebagian karakter dari string.
* **`SUBSTRING_INDEX(str, delim, count)`**: Mengembalikan substring dari sebuah string sebelum sejumlah pemisah (*delimiter*) tertentu ditemukan.
* **`TRIM([{BOTH | LEADING | TRAILING} [remstr] FROM] str)`**: Menghapus spasi atau karakter tertentu di awal dan/atau akhir string.
* **`UCASE(str)` / `UPPER(str)`**: Mengubah seluruh karakter dalam string menjadi huruf besar (kapital).

## Example

Berikut adalah beberapa contoh kode SQL untuk mendemonstrasikan penggunaan *String Functions* pada MySQL.

### code snipet 1

Mendapatkan nilai ASCII dari karakter pertama dan menghitung panjang string (dalam karakter vs *byte*).

```sql
SELECT 
    ASCII('MySQL') AS nilai_ascii,
    CHAR_LENGTH('Halo Dunia') AS jumlah_karakter,
    LENGTH('Halo Dunia') AS jumlah_byte;
-- Output: nilai_ascii = 77 ('M'), jumlah_karakter = 10, jumlah_byte = 10
```

### code snipet 2

Menggabungkan beberapa kolom string dengan `CONCAT` dan `CONCAT_WS`, serta memformat angka.

```sql
SELECT 
    CONCAT('Belajar', ' ', 'MySQL') AS hasil_concat,
    CONCAT_WS(' - ', '2026', 'Depok', 'Indonesia') AS hasil_concat_ws,
    FORMAT(1250500.789, 2) AS hasil_format;
-- Output: 'Belajar MySQL', '2026 - Depok - Indonesia', '1,250,500.79'
```

### code snipet 3

Mencari posisi substring dan mengekstrak bagian tertentu dari string menggunakan `LEFT`, `RIGHT`, dan `SUBSTRING`.

```sql
SELECT 
    INSTR('Pemrograman SQL', 'SQL') AS posisi_instr,
    LEFT('Database', 4) AS dari_kiri,
    RIGHT('Database', 4) AS dari_kanan,
    SUBSTRING('Sistem Informasi', 8, 9) AS hasil_substring;
-- Output: 13, 'Data', 'base', 'Informasi'
```

### code snipet 4

Membersihkan spasi berlebih, mengganti teks, dan membalik string.

```sql
SELECT 
    TRIM('   MySQL Server   ') AS hasil_trim,
    REPLACE('Halo Dunia', 'Dunia', 'Indonesia') AS hasil_replace,
    REVERSE('ABCDE') AS hasil_reverse;
-- Output: 'MySQL Server', 'Halo Indonesia', 'EDCBA'
```

### code snipet 5

Mengubah kapitalisasi huruf (`LOWER`/`UPPER`) dan menambahkan *padding* (`LPAD`) pada kode transaksi.

```sql
SELECT 
    LOWER('BELAJAR DATABASE') AS huruf_kecil,
    UPPER('belajar database') AS huruf_besar,
    LPAD('42', 5, '0') AS kode_padded;
-- Output: 'belajar database', 'BELAJAR DATABASE', '00042'
```

## Security and Privacy

Penggunaan fungsi string di sisi server basis data memerlukan perhatian terhadap aspek keamanan dan privasi berikut:

* **Pencegahan SQL Injection**: Fungsi string (seperti `CONCAT` atau `REPLACE`) sering disalahgunakan dalam serangan *SQL Injection* jika digabungkan dengan input pengguna yang tidak disanitasi. Selalu gunakan *prepared statements* atau *parameterized queries* pada lapisan aplikasi.
* **Perlindungan Data Sensitif (Data Masking)**: Fungsi seperti `LEFT()`, `RIGHT()`, `SUBSTRING()`, `INSERT()`, dan `REPEAT()` sangat berguna untuk menerapkan *data masking* langsung dari query (misalnya menyamarkan sebagian digit nomor telepon, email, atau nomor identitas) guna menjaga privasi pengguna saat data ditampilkan.
* **Risiko Denial of Service (DoS)**: Hindari memberikan parameter ukuran yang terlalu besar dari input pengguna secara langsung ke fungsi yang mengalokasikan memori tinggi seperti `REPEAT(str, count)`, `SPACE(count)`, atau `LPAD(str, len, padstr)` karena dapat membebani memori server.

## Technical Summary

* **Penanganan Nilai `NULL`**: Sebagian besar fungsi string MySQL akan mengembalikan `NULL` apabila salah satu argumennya bernilai `NULL`. Pengecualian utama adalah `CONCAT_WS()`, yang secara otomatis melewati nilai `NULL` (kecuali jika *separator*-nya sendiri yang bernilai `NULL`).
* **Perbedaan Karakter vs Byte**: `CHAR_LENGTH()` menghitung jumlah karakter logis, sedangkan `LENGTH()` menghitung ukuran fisik dalam *byte*. Pada *character set* multi-byte seperti `utf8mb4` (misalnya emoji atau karakter aksen), hasil `LENGTH()` bisa lebih besar dibandingkan `CHAR_LENGTH()`.
* **Indeks Berbasis 1 (1-Based Indexing)**: Tidak seperti kebanyakan bahasa pemrograman yang memulai indeks string dari `0`, fungsi posisi dan ekstraksi string di MySQL (`INSTR`, `LOCATE`, `POSITION`, `SUBSTRING`, `INSERT`, `FIELD`) selalu memulai indeks karakter pertama dari angka `1`.
* **Pengaruh Collation**: Perilaku pencarian dan perbandingan teks (seperti pada `STRCMP()`, `INSTR()`, dan `LOCATE()`) bergantung pada *collation* kolom atau koneksi. Secara default pada MySQL, *collation* bersifat *case-insensitive* (tidak membedakan huruf besar dan kecil).

## Spesifications

Berikut adalah spesifikasi teknis terkait lingkungan eksekusi *MySQL String Functions*:

* **Kategori Fungsi**: *Built-in Scalar String Functions*
* **Tipe Data Input yang Didukung**: `CHAR`, `VARCHAR`, `TINYTEXT`, `TEXT`, `MEDIUMTEXT`, `LONGTEXT`, serta konversi implisit dari tipe numerik dan tanggal/waktu.
* **Tipe Data Output**: String (`VARCHAR`/`TEXT`) atau Numerik (`INT`/`BIGINT` untuk fungsi panjang, kode ASCII, dan posisi/perbandingan).
* **Character Set Default**: `utf8mb4` (direkomendasikan pada MySQL 8.0+) dengan dukungan penuh terhadap karakter Unicode.
* **Batas Ukuran String**: Dibatasi oleh nilai konfigurasi sistem `max_allowed_packet` (default umumnya `64MB` pada MySQL 8.0+).

## Compability

Tabel berikut menunjukkan tingkat kompatibilitas *MySQL String Functions* terhadap beberapa versi MySQL serta sistem manajemen basis data relasional (RDBMS) lainnya.

| Fungsi / Fitur | MySQL 5.7 | MySQL 8.0 / 8.4+ | MariaDB | PostgreSQL | SQL Server |
| :--- | :---: | :---: | :---: | :---: | :---: |
| `ASCII()` | Didukung | Didukung | Didukung | Didukung | Didukung |
| `CHAR_LENGTH()` | Didukung | Didukung | Didukung | Didukung | Gunakan `LEN()` |
| `CONCAT()` | Didukung | Didukung | Didukung | Didukung | Didukung |
| `CONCAT_WS()` | Didukung | Didukung | Didukung | Didukung | Didukung (2017+) |
| `FIND_IN_SET()` | Didukung | Didukung | Didukung | Tidak langsung | Tidak langsung |
| `FORMAT()` | Didukung | Didukung | Didukung | Gunakan `TO_CHAR()` | Didukung |
| `INSTR()` | Didukung | Didukung | Didukung | Gunakan `POSITION()` | Gunakan `CHARINDEX()` |
| `LEFT()` / `RIGHT()` | Didukung | Didukung | Didukung | Didukung | Didukung |
| `LOWER()` / `UPPER()` | Didukung | Didukung | Didukung | Didukung | Didukung |
| `LPAD()` / `RPAD()` | Didukung | Didukung | Didukung | Didukung | Tidak langsung |
| `REPLACE()` / `REVERSE()` | Didukung | Didukung | Didukung | Didukung | Didukung |
| `SUBSTRING()` / `SUBSTR()` | Didukung | Didukung | Didukung | Didukung | Didukung (`SUBSTRING`) |
| `TRIM()` / `LTRIM()` / `RTRIM()` | Didukung | Didukung | Didukung | Didukung | Didukung |

## Reference

- Oracle Corporation. (n.d.). *MySQL 8.0 Reference Manual: 14.8 String Functions and Operators*. MySQL Documentation. dari https://dev.mysql.com/doc/refman/8.0/en/string-functions.html
- W3Schools. (n.d.). *MySQL Functions: String Functions*. dari https://www.w3schools.com/mysql/mysql_ref_functions.asp
