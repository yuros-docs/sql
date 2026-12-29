---
tanggal: 25 Desember 2026
judul: SQL Not Null
kelompok: ""
jenis: 1
ketentuan: pemograman
pemilik: Raisha Robiatus Sholihah
keterangan: Penjelasan SQL Not Null beserta contoh kode
---

#### General ####
SQL Not Null adalah aturan yang membuat sebuah kolom wajib diisi. Secara bawaan (default), kolom di SQL boleh bernilai NULL, alias tidak punya nilai. Begitu dipasangi NOT NULL, kita tidak bisa menambah atau mengubah data kalau hasilnya membuat kolom tersebut kosong. Secara sederhana, mirip tanda bintang merah (*) di Google Form yang artinya harus diisi.

#### Attribute ####
##### NOT NULL pada CREATE TABLE #####

Kalau aturan ini mau dipasang sejak tabel dibuat, tuliskan NOT NULL di belakang tipe data kolom yang diinginkan. Kode berikut membuat tabel Persons dengan kolom ID, LastName, dan FirstName yang wajib diisi.
```
CREATE TABLE Persons (
    ID int NOT NULL,
    LastName varchar(255) NOT NULL,
    FirstName varchar(255) NOT NULL,
    Age int
);
```

|Kode|Arti|
|----|----|
|CREATE TABLE Persons (|Buat tabel baru bernama "Persons"|
|ID int NOT NULL,|Kolom ID berisi bilangan bulat dan wajib diisi|
|LastName varchar(255) NOT NULL,|Nama belakang berisi teks maksimal 255 karakter, wajib diisi|
|FirstName varchar(255) NOT NULL,|Nama depan berisi teks maksimal 255 karakter, wajib diisi|
|Age int|Umur berisi bilangan bulat, boleh kosong|
|);|Penutup daftar kolom sekaligus akhir perintah|

##### NOT NULL pada ALTER TABLE #####
Kalau tabelnya sudah telanjur ada, aturan ini tetap bisa ditambahkan lewat ALTER TABLE. Perintah berikut membuat kolom Age pada tabel Persons menjadi wajib diisi.

Syntax for SQL Server / MS Access:
```
ALTER TABLE Persons
ALTER COLUMN Age int NOT NULL;
```
Syntax for MySQL:
```
ALTER TABLE Persons
MODIFY COLUMN Age int NOT NULL;
```
Syntax for Oracle 10G+:
```
ALTER TABLE Persons
MODIFY Age int NOT NULL;
```

##### Menghapus NOT NULL Constraint #####
Kalau kolom tersebut mau dibolehkan kosong lagi, aturannya dicabut dengan mengganti NOT NULL menjadi NULL.

Syntax for SQL Server / MS Access:
```
ALTER TABLE Persons
ALTER COLUMN Age int NULL;
```
Syntax for MySQL:
```
ALTER TABLE Persons
MODIFY COLUMN Age int NULL;
```
Syntax for Oracle 10G+:
```
ALTER TABLE Persons
MODIFY Age int NULL;
```

|Kode|Arti|
|----|----|
|ALTER TABLE Persons|Mengubah tabel Persons yang sudah ada|
|ALTER COLUMN|Mengubah aturan kolom yang sudah ada|
|MODIFY COLUMN|Mengubah aturan kolom yang sudah ada|
|MODIFY|Mengubah aturan kolom yang sudah ada|
|Age int NOT NULL|Kolom Age bertipe bilangan bulat dan sekarang wajib diisi|
|Age int NULL|Kolom Age bertipe bilangan bulat dan sekarang boleh dikosongkan|
|;|Tanda perintah selesai|

#### Example ####
###### code snipet 1 #####
Data Mahasiswa
```
CREATE TABLE Mahasiswa (
    NIM int NOT NULL,
    Nama varchar(100) NOT NULL,
    Alamat varchar(255)
);
```
NIM dan Nama wajib diisi karena merupakan data utama mahasiswa.

##### code snipet 2 #####
Data Buku
```
CREATE TABLE Buku (
    KodeBuku int NOT NULL,
    Judul varchar(150) NOT NULL,
    Penulis varchar(100)
);
```
KodeBuku dan Judul tidak boleh kosong supaya setiap buku punya keterangan dasar.

##### code snipet 3 #####
Data Produk
```
CREATE TABLE Produk (
    NamaProduk varchar(100) NOT NULL,
    Harga int NOT NULL,
    Deskripsi varchar(255)
);
```
NamaProduk dan Harga harus ada, sedangkan Deskripsi boleh kosong.

##### code snipet 4 #####
Data Akun Pengguna
```
CREATE TABLE Akun (
    Username varchar(50) NOT NULL,
    Sandi varchar(255) NOT NULL,
    NoHP varchar(20)
);
```
Username dan Sandi wajib diisi, sedangkan NoHP boleh kosong.

##### code snipet 5 #####
Data Pesanan
```
CREATE TABLE Pesanan (
    IDPesanan int NOT NULL,
    TanggalPesan date NOT NULL,
    Catatan varchar(255)
);
```
IDPesanan dan TanggalPesan harus tercatat, sedangkan Catatan boleh dikosongkan.

#### Security and Privacy ####
* NOT NULL hanya memastikan kolom punya nilai, bukan memastikan nilainya benar. Teks kosong '' masih diterima di banyak database (Oracle menganggapnya NULL).
* Jangan mewajibkan data pribadi yang tidak benar-benar dibutuhkan, misalnya nomor HP atau alamat.
* Kata sandi tidak boleh disimpan sebagai teks asli. Simpan dalam bentuk hash.
* NOT NULL tidak mengatur hak akses dan tidak mencegah SQL Injection.

#### Technical Summary ####
* NOT NULL berlaku untuk satu kolom dan diperiksa saat data ditambah atau diubah.
* Kolom yang tidak diberi NOT NULL pada umumnya boleh bernilai NULL.
* Sebelum menambahkan NOT NULL ke tabel yang berisi data, pastikan tidak ada nilai NULL di kolom tersebut.
* NULL berbeda dengan angka 0. Untuk mencari NULL gunakan IS NULL, bukan = NULL.
* NOT NULL bisa digabung dengan DEFAULT supaya kolom terisi otomatis jika tidak disebutkan.

#### Spesifications ####
|Aspek|Keterangan|
|-----|----------|
|Bahasa|SQL (Structured Query Language)|
|Standar|ISO/IEC 9075|
|Jenis|	Constraint pada kolom|
|Jenis perintah|DDL (Data Definition Language)|
|Perintah terkait|CREATE TABLE, ALTER TABLE|

#### Compability ####
|Database|CREATE TABLE|Cara mengubah pada tabel yang sudah ada|
|--------|------------|---------------------------------------|
|MySQL|Didukung|MODIFY COLUMN Age int NOT NULL|
|SQL Server|Didukung|ALTER COLUMN Age int NOT NULL|
|MS Access|Didukung|ALTER COLUMN Age int NOT NULL|
|Oracle|Didukung|MODIFY Age NOT NULL|
|PostgreSQL|Didukung|ALTER COLUMN Age SET NOT NULL atau DROP NOT NULL|
|SQLite|Didukung|ALTER COLUMN Age SET NOT NULL atau DROP NOT NULL, mulai versi 3.53.0|

Setiap perintah pada kolom terakhir diawali dengan ALTER TABLE Persons.

#### Reference ####
W3Schools. (t.t.). SQL NOT NULL constraint. Diakses 25 Desember 2026, dari https://www.w3schools.com/sql/sql_notnull.asp

