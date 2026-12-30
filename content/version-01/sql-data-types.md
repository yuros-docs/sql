---
date: 2026-12-28T19:56:00+07:00
title: "SQL Data Types"
group: "SQL"
sorts: 70
terms: "Database Technology"
owner: "Shalwa Hilma"
description: "Tipe Data SQL"
---

## General

Tipe data SQL adalah jenis data yang menentukan nilai apa saja yang dapat disimpan dalam suatu kolom tabel, misalnya angka bulat, teks, tanggal, atau data biner. Setiap kolom dalam tabel wajib punya nama dan tipe data. Pemilihan tipe data perlu disesuaikan dengan isi data agar penyimpanan lebih teratur dan penggunaan ruang lebih efisien 

### Sintaks Dasar

Sintaks digunakan untuk membuat tabel baru dengan menentukan nama kolom dan tipe data yang sesuai dengan data yang akan disimpan.

```sql
CREATE TABLE nama_tabel (
  nama_kolom1 TIPE_DATA,
  nama_kolom2 TIPE_DATA(ukuran)
);
```

> Nama tipe data bisa berbeda di tiap database. Walaupun namanya sama, ukuran dan detailnya bisa berbeda, jadi selalu cek dokumentasi database yang dipakai.

## Attribute

### Tipe Data MySQL

MySQL membagi tipe data menjadi tiga kelompok utama: string, numerik, serta tanggal dan waktu.

#### 1. String

Tipe data string digunakan untuk menyimpan teks, seperti nama, alamat, atau kode. 

| Tipe data | Penjelasan |
|-----------|------------|
| `CHAR(size)` | Teks dengan panjang tetap, 0 sampai 255 karakter. Default 1 |
| `VARCHAR(size)` | Teks dengan panjang berubah-ubah, maksimal 65535 |
| `BINARY(size)` | Seperti `CHAR`, tetapi menyimpan byte biner. Default 1 |
| `VARBINARY(size)` | Seperti `VARCHAR`, tetapi menyimpan byte biner |
| `TINYBLOB` | Data biner, maksimal 255 byte |
| `BLOB(size)` | Data biner, maksimal 65535 byte |
| `MEDIUMBLOB` | Data biner, maksimal 16777215 byte |
| `LONGBLOB` | Data biner, maksimal 4 GB |
| `TINYTEXT` | Teks, maksimal 255 |
| `TEXT(size)` | Teks, maksimal 65535 byte |
| `MEDIUMTEXT` | Teks, maksimal 16777215 |
| `LONGTEXT` | Teks, maksimal 4 GB |
| `ENUM(a, b, ...)` | Hanya boleh satu nilai dari daftar pilihan. Daftarnya maksimal 65535 nilai |
| `SET(a, b, ...)` | Boleh nol atau beberapa nilai dari daftar. Daftarnya maksimal 64 nilai |

Kalau nilai yang dimasukkan tidak ada di daftar `ENUM`, yang tersimpan adalah nilai kosong. Pada MySQL versi baru dengan pengaturan bawaan (strict mode), data seperti itu ditolak dengan pesan error.

Contoh pemakaian `ENUM` dan `SET`. `ENUM` hanya menerima satu pilihan, sedangkan `SET` bisa beberapa sekaligus:

```sql
CREATE TABLE kaos (
  ukuran ENUM('S', 'M', 'L'),
  warna  SET('merah', 'putih', 'hitam')
);
INSERT INTO kaos VALUES ('M', 'merah,hitam'), ('L', 'putih');
SELECT * FROM kaos;
```

**Output:**

```text
+--------+-------------+
| ukuran | warna       |
+--------+-------------+
| M      | merah,hitam |
| L      | putih       |
+--------+-------------+
```

#### 2. Numerik

Tipe data numerik digunakan untuk menyimpan angka. 

| Tipe data | Rentang signed | Rentang unsigned |
|-----------|----------------|------------------|
| `TINYINT` | -128 sampai 127 | 0 sampai 255 |
| `SMALLINT` | -32768 sampai 32767 | 0 sampai 65535 |
| `MEDIUMINT` | -8388608 sampai 8388607 | 0 sampai 16777215 |
| `INT` / `INTEGER` | -2147483648 sampai 2147483647 | 0 sampai 4294967295 |
| `BIGINT` | -9223372036854775808 sampai 9223372036854775807 | 0 sampai 18446744073709551615 |

| Tipe data | Penjelasan |
|-----------|------------|
| `BIT(size)` | Nilai bit, 1 sampai 64 bit. Default 1 |
| `TINYINT(size)`, `INT(size)`, dan sejenisnya | `size` hanya mengatur lebar tampilan minimum (maksimal 255), bukan besar angka yang bisa disimpan |
| `BOOL` / `BOOLEAN` | Nol berarti salah, selain nol berarti benar |
| `DECIMAL(size, d)` / `DEC` | Angka desimal yang presisi. `size` adalah jumlah semua digit (maksimal 65, default 10), `d` adalah digit di belakang koma (maksimal 30, default 0) |
| `FLOAT(p)` | Angka pecahan. Nilai `p` 0 sampai 24 menjadi `FLOAT`, 25 sampai 53 menjadi `DOUBLE` |
| `DOUBLE(size, d)` / `DOUBLE PRECISION` | Angka pecahan dengan presisi lebih besar daripada `FLOAT`, sampai sekitar 1.79E+308. `size` jumlah digit, `d` digit di belakang koma |

Untuk bentuk `FLOAT(size, d)` sudah tidak disarankan sejak MySQL 8.0.17 dan akan dihapus di versi mendatang.

Istilah **signed** berarti kolom bisa menyimpan angka negatif. **Unsigned** hanya untuk nol dan angka positif, sehingga batas atasnya dua kali lebih besar.

Contoh perbedaan `DECIMAL` dan `FLOAT`. `DECIMAL` menyimpan angka persis, sedangkan `FLOAT` hanya mendekati:

```sql
CREATE TABLE harga (
  a DECIMAL(10, 2),
  b FLOAT
);
INSERT INTO harga VALUES (1234567.89, 1234567.89);
SELECT * FROM harga;
```
**Output:**

```text
+------------+---------+
| a          | b       |
+------------+---------+
| 1234567.89 | 1234570 |
+------------+---------+
```

Karena itu, `DECIMAL` lebih cocok untuk menyimpan uang.

#### 3. Tanggal dan Waktu

Tipe data tanggal dan waktu digunakan untuk menyimpan informasi waktu. 

| Tipe data | Format | Rentang |
|-----------|--------|---------|
| `DATE` | `YYYY-MM-DD` | 1000-01-01 sampai 9999-12-31 |
| `DATETIME` | `YYYY-MM-DD hh:mm:ss` | 1000-01-01 00:00:00 sampai 9999-12-31 23:59:59 |
| `TIMESTAMP` | `YYYY-MM-DD hh:mm:ss` | 1970-01-01 00:00:01 UTC sampai 2038-01-19 03:14:07 UTC |
| `TIME` | `hh:mm:ss` | -838:59:59 sampai 838:59:59 |
| `YEAR` | `YYYY` | 1901 sampai 2155, dan 0000 |

- `TIMESTAMP` disimpan sebagai jumlah detik sejak 1 Januari 1970 UTC.
- `DATETIME` dan `TIMESTAMP` bisa terisi otomatis memakai `DEFAULT CURRENT_TIMESTAMP` dan `ON UPDATE CURRENT_TIMESTAMP`.
- Tambahan `(fsp)` seperti `DATETIME(3)` atau `TIME(3)` mengatur jumlah angka pecahan detik.
- Halaman W3Schools menulis batas akhir `TIMESTAMP` tanggal 2038-01-09. Itu salah ketik, yang benar 2038-01-19.

Contoh kolom waktu yang terisi otomatis:

```sql
CREATE TABLE catatan (
  isi     VARCHAR(50),
  tanggal DATE,
  jam     TIME,
  dibuat  DATETIME DEFAULT CURRENT_TIMESTAMP
);
INSERT INTO catatan (isi, tanggal, jam) VALUES ('Remedial', '2026-12-28', '08:00:00');
SELECT * FROM catatan;
```
**Output:**

```text
+----------+------------+----------+---------------------+
| isi      | tanggal    | jam      | dibuat              |
+----------+------------+----------+---------------------+
| Remedial | 2026-12-28 | 08:00:00 | 2026-12-24 11:21:34 |
+----------+------------+----------+---------------------+
```

Kolom `dibuat` tidak diisi saat `INSERT`, tetapi MySQL otomatis menuliskan waktu saat itu.

### Tipe Data SQL Server

SQL Server juga membagi tipe datanya menjadi string, numerik, serta tanggal dan waktu, ditambah beberapa tipe khusus. Tipe yang diawali huruf `n` (`nchar`, `nvarchar`) memakai Unicode, sehingga bisa menyimpan huruf dari berbagai bahasa.

#### String

| Tipe data | Penjelasan | Penyimpanan |
|-----------|------------|-------------|
| `char(n)` | Teks non-Unicode, panjang tetap, maksimal 8000 | n byte |
| `varchar(n)` | Teks non-Unicode, panjang berubah, maksimal 8000 | n byte + 2 byte |
| `varchar(max)` | Teks non-Unicode berukuran besar | sampai 2 GB |
| `nchar(n)` | Teks Unicode, panjang tetap, maksimal 4000 | 2 x n byte |
| `nvarchar(n)` | Teks Unicode, panjang berubah, maksimal 4000 | 2 x n byte + 2 byte |
| `nvarchar(max)` | Teks Unicode berukuran besar | sampai 2 GB |
| `binary(n)` | Data biner, panjang tetap, maksimal 8000 | n byte |
| `varbinary(n)` | Data biner, panjang berubah, maksimal 8000 | panjang data + 2 byte |
| `varbinary(max)` | Data biner berukuran besar | sampai 2 GB |

#### Numerik

| Tipe data | Penjelasan | Penyimpanan |
|-----------|------------|-------------|
| `bit` | 0, 1, atau NULL | |
| `tinyint` | 0 sampai 255 | 1 byte |
| `smallint` | -32.768 sampai 32.767 | 2 byte |
| `int` | -2.147.483.648 sampai 2.147.483.647 | 4 byte |
| `bigint` | -9.223.372.036.854.775.808 sampai 9.223.372.036.854.775.807 | 8 byte |
| `decimal(p,s)` / `numeric(p,s)` | Angka presisi. `p` jumlah digit (1 sampai 38, default 18), `s` digit di belakang koma (default 0) | 5 sampai 17 byte |
| `smallmoney` | Uang, -214.748,3648 sampai 214.748,3647 | 4 byte |
| `money` | Uang, -922.337.203.685.477,5808 sampai 922.337.203.685.477,5807 | 8 byte |
| `float(n)` | Pecahan. `float(24)` memakai 4 byte, `float(53)` memakai 8 byte | 4 atau 8 byte |
| `real` | Pecahan, -3.40E+38 sampai 3.40E+38 | 4 byte |

#### Tanggal dan Waktu

| Tipe data | Penjelasan | Penyimpanan |
|-----------|------------|-------------|
| `date` | Tanggal saja, tahun 0001 sampai 9999 | 3 byte |
| `time` | Waktu saja, ketelitian 100 nanodetik | 3 sampai 5 byte |
| `datetime` | Tahun 1753 sampai 9999, ketelitian 3,33 milidetik | 8 byte |
| `datetime2` | Tahun 0001 sampai 9999, ketelitian 100 nanodetik | 6 sampai 8 byte |
| `smalldatetime` | 1 Januari 1900 sampai 6 Juni 2079, ketelitian 1 menit | 4 byte |
| `datetimeoffset` | Seperti `datetime2`, ditambah selisih zona waktu | 8 sampai 10 byte |
| `timestamp` | Angka unik yang berubah setiap baris dibuat atau diubah, bukan waktu sebenarnya | |

Sebuah tabel hanya boleh punya satu kolom `timestamp`.

#### Tipe Lain

| Tipe data | Penjelasan |
|-----------|------------|
| `sql_variant` | Menampung berbagai tipe data sampai 8000 byte, kecuali `text`, `ntext`, dan `timestamp` |
| `uniqueidentifier` | Menyimpan GUID, yaitu ID yang unik secara global |
| `xml` | Menyimpan data XML, maksimal 2 GB |
| `cursor` | Menyimpan referensi ke cursor untuk operasi database |
| `table` | Menyimpan hasil query untuk diproses nanti |

### Tipe Data MS Access

MS Access memakai nama tipe yang lebih sederhana dibandingkan MySQL dan SQL Server.

| Tipe data | Penjelasan | Penyimpanan |
|-----------|------------|-------------|
| `Text` | Teks atau gabungan teks dan angka, maksimal 255 karakter | |
| `Memo` | Teks panjang sampai 65.536 karakter. Bisa dicari, tidak bisa diurutkan | |
| `Byte` | 0 sampai 255 | 1 byte |
| `Integer` | -32.768 sampai 32.767 | 2 byte |
| `Long` | -2.147.483.648 sampai 2.147.483.647 | 4 byte |
| `Single` | Pecahan presisi tunggal | 4 byte |
| `Double` | Pecahan presisi ganda | 8 byte |
| `Currency` | Uang, 15 digit bilangan bulat dan 4 angka desimal. Mata uang negaranya bisa dipilih | 8 byte |
| `AutoNumber` | Nomor otomatis tiap baris, biasanya mulai dari 1 | 4 byte |
| `Date/Time` | Tanggal dan waktu | 8 byte |
| `Yes/No` | Nilai logika, bisa ditampilkan sebagai Yes/No, True/False, atau On/Off. Di kode, True bernilai -1 dan False bernilai 0. Tidak boleh NULL | 1 bit |
| `Ole Object` | Gambar, audio, video, atau data biner besar lain | sampai 1 GB |
| `Hyperlink` | Link ke file lain atau halaman web | |
| `Lookup Wizard` | Daftar pilihan dalam bentuk dropdown | 4 byte |

## Example

### Contoh 1: Tabel Siswa dengan Berbagai Tipe Data

```sql
CREATE TABLE siswa (
  id            INT AUTO_INCREMENT PRIMARY KEY,
  nama          VARCHAR(50),
  jenis_kelamin ENUM('L', 'P'),
  tanggal_lahir DATE,
  nilai_rata    DECIMAL(5, 2),
  aktif         BOOLEAN
);

INSERT INTO siswa (nama, jenis_kelamin, tanggal_lahir, nilai_rata, aktif) VALUES
  ('Andi',  'L', '2008-05-14', 87.456, TRUE),
  ('Bunga', 'P', '2009-01-30', 92.5,   TRUE),
  ('Citra', 'P', '2008-11-02', 78,     FALSE);

SELECT * FROM siswa;
```

**Output:**

```text
+----+-------+---------------+---------------+------------+-------+
| id | nama  | jenis_kelamin | tanggal_lahir | nilai_rata | aktif |
+----+-------+---------------+---------------+------------+-------+
|  1 | Andi  | L             | 2008-05-14    |      87.46 |     1 |
|  2 | Bunga | P             | 2009-01-30    |      92.50 |     1 |
|  3 | Citra | P             | 2008-11-02    |      78.00 |     0 |
+----+-------+---------------+---------------+------------+-------+
```

**Penjelasan:**

- `nilai_rata` bertipe `DECIMAL(5, 2)`, jadi 87.456 dibulatkan menjadi 87.46 dan 78 ditampilkan sebagai 78.00.
- `aktif` bertipe `BOOLEAN`. MySQL menyimpannya sebagai angka, jadi `TRUE` tampil sebagai 1 dan `FALSE` sebagai 0.
- `jenis_kelamin` bertipe `ENUM`, jadi hanya menerima `L` atau `P`.

### Contoh 2: Penggunaan untuk tipe data karyawan

```sql
CREATE TABLE karyawan (
    id_karyawan     INT,
    nama            VARCHAR(100),
    tanggal_lahir   DATE,
    gaji            DECIMAL(10,2)
);

INSERT INTO karyawan (Id_karyawan, nama, tanggal_lahir, gaji) VALUES 
  (1, 'Andi', '2002-05-10', 4500000.00);

SELECT * FROM karyawan;
```

**Output:**

| Id_karyawan | nama | tanggal_lahir | Gaji |
|-------------|------|---------------|------|
| 1           | Andi | 2002-05-10    | 4500000.00 |

**Penjelasan:**
- `INT digunakan untuk menyimpan nomor identitas karyawan.
- `VARCHAR(100) digunakan untuk menyimpan nama.
- `DATE digunakan untuk menyimpan tanggal lahir.
- `DECIMAL(10,2) digunakan untuk menyimpan gaji yang dapat memiliki angka desimal.

### Contoh 3: Penggunaan Tipe Data untuk Data Produk 

```sql
CREATE TABLE produk (
    id_produk     INT,
    nama_produk   VARCHAR(100),
    harga         DECIMAL(10,2),
    stok          INT
);

INSERT INTO produk (id_produk, nama_produk, harga, stok) VALUES 
  (101, 'Buku Tulis', 15000.50, 20);

SELECT * FROM produk;
```

**Output:**

| id_produk | nama_produk | harga | stok |
|-----------|-------------|-------|------|
| 101 | Buku Tulis | 15000.50 | 20 |

**Penjelasan:**

Pada contoh ini, INT digunakan untuk nomor produk dan jumlah stok. VARCHAR digunakan untuk nama produk, sedangkan DECIMAL digunakan untuk menyimpan harga agar nilai desimal tetap akurat. 

### Contoh 4: Penerapan Data Types pada SQL Server Pada Tabel Mahasiswa 

```sql
CREATE TABLE Mahasiswa (
    NIM           BIGINT,
    Nama          NVARCHAR(100),
    Tanggal_Lahir DATE,
    IPK           DECIMAL(3,2),
    Status_Aktif  BIT
);

INSERT INTO Mahasiswa (NIM, Nama, Tanggal_Lahir, IPK, Status_Aktif) VALUES 
  (2308123456, 'Citra', '2006-05-12', 3.75, 1);

SELECT * FROM Mahasiswa;
```

**Output:**

| NIM	| Nama	| Tanggal_Lahir | IPK	| Status_Aktif |
|-----|-------|---------------|-----|--------------|
| 2308123456 |	Citra |	2006-05-12 | 3.75 | 1 |

**Penjelasan:**

- `BIGINT`: menyimpan bilangan bulat berukuran besar.
- `NVARCHAR`: menyimpan teks dengan panjang yang bervariasi.
- `DATE`: menyimpan tanggal.
- `DECIMAL`: menyimpan angka desimal dengan ketelitian tertentu.
- `BIT`: menyimpan nilai 0 atau 1, dengan 1 berarti aktif dan 0 berarti tidak aktif.

### Contoh 5: Penerapan Data Types pada MS Access Pada Tabel Koleksi Perpustakaan

```sql
CREATE TABLE Koleksi (
    ID_Koleksi AUTOINCREMENT PRIMARY KEY,
    Judul_Buku TEXT(100),
    Jumlah_Buku NUMBER,
    Tanggal_Pengadaan DATETIME,
    Status_Tersedia YESNO
);
```

**Memasukkan data:**

```sql
INSERT INTO Koleksi (Judul_Buku, Jumlah_Buku, Tanggal_Pengadaan, Status_Tersedia) VALUES
    ('Pengantar Ilmu Perpustakaan',15, #12/20/2026#, True);
```

**Menampilkan data:**

```sql
SELECT * FROM Koleksi;
```

**Output:**

| ID_Koleksi | Judul_Buku                  | Jumlah_Buku | Tanggal_Pengadaan | Status_Tersedia |
| ---------- | --------------------------- | ----------- | ----------------- | --------------- |
| 1          | Pengantar Ilmu Perpustakaan | 15          | 20/12/2026        | Yes             |

**Penjelasan:**

- `AUTOINCREMENT`: menghasilkan nomor ID secara otomatis.
- `TEXT`: menyimpan judul buku berupa teks.
- `NUMBER`: menyimpan jumlah buku.
- `DATETIME`: menyimpan tanggal pengadaan buku.
- `YESNO`: menyimpan status ketersediaan buku dengan nilai Yes atau No.

## Security and Privacy

- Validasi data, gunakan tipe data dan ukuran kolom yang sesuai agar data yang dimasukkan sesuai format.
- Perlindungan data, lindungi informasi pribadi dan batasi akses hanya kepada pengguna yang berwenang.
- Pengelolaan data, lakukan pencadangan secara berkala dan berhati-hati saat mengubah atau menghapus data.

## Technical Summary
Tipe data saat tabel dibuat menggunakan perintah CREATE TABLE. MySQL, SQL Server, dan MS Access memiliki pilihan tipe data yang berbeda disesuaikan dengan jenis nilai yang akan disimpan, seperti teks, angka, tanggal, atau data biner.

## Spesifications

| Spesifikasi | Keterangan |
|---|---|
| Sistem database | MySQL, SQL Server, dan MS Access. |
| Kelompok tipe data | String, numerik, tanggal dan waktu, serta tipe khusus. |
| Ukuran data | Memiliki batas ukuran dan rentang nilai yang berbeda. |
| Penerapan | Ditentukan saat membuat tabel dengan `CREATE TABLE`. |

## Compability

| Kebutuhan | MySQL | SQL Server | MS Access |
|---|---|---|---|
| Teks | `VARCHAR` | `VARCHAR` | `Text` |
| Angka | `INT` | `INT` | `Integer` |
| Desimal | `DECIMAL` | `DECIMAL` | `Currency` |
| Tanggal | `DATE` | `DATE` | `Date/Time` |
| Logika | `BOOLEAN` | `BIT` | `Yes/No` |

## Reference

W3Schools. (n.d.). *SQL data types*. https://www.w3schools.com/sql/sql_datatypes.asp
