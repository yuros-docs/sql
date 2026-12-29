---
tanggal: 25 Desember 2026
judul: SQL Unique
kelompok: ""
jenis: 1
ketentuan: pemograman
pemilik: Raisha Robiatus Sholihah
keterangan: Penjelasan SQL Unique beserta contoh kode
---

#### General ####
SQL UNIQUE Constraint adalah aturan yang melarang adanya data kembar di suatu kolom. Jadi, nilai di tiap baris harus berbeda.

UNIQUE mirip dengan PRIMARY KEY karena sama-sama menjaga keunikan, baik pada satu kolom maupun gabungan beberapa kolom. Bedanya, satu tabel boleh punya banyak UNIQUE, tetapi hanya boleh punya satu PRIMARY KEY.

#### Attribute ####
##### UNIQUE pada CREATE TABLE #####

Pada contoh ini, kolom ID di tabel Persons dibuat tidak boleh kembar.
```
-- SQL Server / Oracle / MS Access
CREATE TABLE Persons (
    ID int NOT NULL UNIQUE,        -- angka, wajib diisi, tidak boleh kembar
    LastName varchar(255) NOT NULL, -- teks maksimal 255 karakter, wajib diisi
    FirstName varchar(255),         -- teks, boleh kosong
    Age int                         -- angka, boleh kosong
);
```

```
-- MySQL
CREATE TABLE Persons (
    ID int NOT NULL,
    LastName varchar(255) NOT NULL,
    FirstName varchar(255),
    Age int,
    UNIQUE (ID)                     -- aturan ditulis terpisah
);
```

##### Memberi nama pada UNIQUE #####
Aturan bisa diberi nama supaya gampang dikelola, sekaligus diterapkan ke beberapa kolom. Yang tidak boleh kembar adalah kombinasi ID dan LastName. ID yang sama masih boleh muncul asalkan LastName-nya berbeda.
```
CREATE TABLE Persons (
    ID int NOT NULL,
    LastName varchar(255) NOT NULL,
    FirstName varchar(255),
    Age int,
    CONSTRAINT UC_Person UNIQUE (ID,LastName) -- UC_Person = nama aturan
);
```

##### UNIQUE pada ALTER TABLE #####
Kalau tabelnya sudah dibuat, pakai ALTER TABLE. Pastikan datanya belum ada yang kembar, karena perintahnya akan gagal.
```
-- Satu kolom
ALTER TABLE Persons
ADD UNIQUE (ID);
```
```
-- Beberapa kolom, dengan nama
ALTER TABLE Persons
ADD CONSTRAINT UC_Person UNIQUE (ID,LastName);
```
##### Menghapus UNIQUE #####
Setelah aturan dihapus, kolom boleh diisi data yang sama, selama tidak ada aturan lain yang melarangnya.
```
-- MySQL (UNIQUE disimpan sebagai indeks)
ALTER TABLE Persons
DROP INDEX UC_Person;
```
```
-- SQL Server / Oracle / MS Access
ALTER TABLE Persons
DROP CONSTRAINT UC_Person;
```

#### Example ####
##### code snipet 1 #####
Data Email Pengguna
```
CREATE TABLE Pengguna (
    ID int,
    Email varchar(100) UNIQUE
);
```
Satu email hanya untuk satu pengguna.

##### code snipet 2 #####
Data NIM Mahasiswa
```
CREATE TABLE Mahasiswa (
    NIM int NOT NULL UNIQUE,
    Nama varchar(100)
);
```
NIM wajib diisi dan setiap mahasiswa harus punya NIM yang berbeda.

##### code snipet 3 #####
Data Kode Produk
```
CREATE TABLE Produk (
    KodeProduk varchar(20),
    NamaProduk varchar(100),
    UNIQUE (KodeProduk)
);
```
KodeProduk tidak boleh kembar. Aturannya ditulis terpisah di bawah daftar kolom.

##### code snipet 4 #####
Data Kursi Bioskop
```
CREATE TABLE Kursi (
    NoStudio int,
    NoKursi int,
    CONSTRAINT UC_Kursi UNIQUE (NoStudio, NoKursi)
);
```
Gabungan NoStudio dan NoKursi harus unik, sehingga satu kursi tidak tercatat dua kali di studio yang sama.

##### code snipet 5 #####
Data Nomor HP Pelanggan
```
CREATE TABLE Pelanggan (
    ID int,
    NoHP varchar(20)
);

ALTER TABLE Pelanggan
ADD CONSTRAINT UC_NoHP UNIQUE (NoHP);
```

Aturan UNIQUE pada NoHP ditambahkan setelah tabel dibuat.

#### Security and Privacy ####
* Pesan "email sudah terdaftar" bisa dipakai orang lain untuk menebak siapa yang punya akun, jadi tampilkan pesan dengan hati-hati.
* Email dan nomor HP adalah data pribadi, sehingga aksesnya perlu dibatasi.
UNIQUE tidak mengatur hak akses dan tidak mencegah SQL Injection.

#### Technical Summary ####
* UNIQUE diperiksa saat data ditambah atau diubah.
* Database umumnya membuat indeks untuk menegakkan UNIQUE.
* Perlakuan NULL berbeda: SQL Server hanya mengizinkan satu NULL pada satu kolom UNIQUE, sedangkan MySQL, PostgreSQL, dan SQLite mengizinkan lebih dari satu.
* Tambahkan NOT NULL jika kolom wajib diisi.
  
#### Spesifications ####
* Bahasa: SQL (Structured Query Language)
* Standar: ISO/IEC 9075
* Jenis: Constraint pada satu atau beberapa kolom
* Perintah terkait: CREATE TABLE, ALTER TABLE

#### Compability ####
|Database|Menambah pada tabel lama|Menghapus|
|--------|------------------------|---------|
|MySQL|ADD CONSTRAINT|DROP INDEX|
|SQL Server, Oracle, MS Access, PostgreSQL|ADD CONSTRAINT|DROP CONSTRAINT|
|SQLite|CREATE UNIQUE INDEX|DROP INDEX (untuk indeks yang dibuat terpisah)|

#### Reference ####
W3Schools. (t.t.). SQL UNIQUE constraint. Diakses 25 Desember 2026, dari https://www.w3schools.com/sql/sql_unique.asp
