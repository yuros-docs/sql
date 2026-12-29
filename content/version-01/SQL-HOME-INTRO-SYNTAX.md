
|date: |2026-12-24T09:00:00+07:00|
|----------|----------|
|title:| "Dart HOME, Dart INTRO, dan Dart SYNTAX"|
|group:| "Dart Programming"|
|sorts: |1|
|terms: |"programing"|
|owner: |Ideta Aicida Nurhaliza|
|description: |"Dokumentasi mengenai pengenalan bahasa pemrograman Dart, fungsi dan kegunaannya, serta sintaks dasar Dart beserta contoh penerapannya dalam penulisan kode program."|


## SQL HOME
SQL (Structured Query Language) adalah bahasa standar untuk menyimpan,memanipulasi, dan mengambil data dalam basis data.Sql dapat digunakan pada berbagai sistem database, seperti MySQL, SQL Server, MS Access, Oeacle, PostgreSQL,dan lainnya.

### 5 Contoh SQL HOME: SELECT * FROM Customers;
1. Menampilkan seluruh kolom dan data dari tabel Mahasiswa.

``` SELECT * FROM Mahasiswa; ```

2. Menampilan kolom Nama saja.

``` SELECT Nama FROM Mahasiswa; ``` 

3. Menampilkan data mahasiswa berdasarkan NIM tertentu.
  
```
SELECT * FROM Mahasiswa 
WHERE NIM = '1251170019'
``` 

4. Menambahkan satu data mahasiswa ke dalam tabel.

``` 
INSERT INTO Mahasiswa (NIM, Nama)
VALUES ('1251170019' , 'Ian');
``` 

5. Mengurutkan data mahasiswa berdasarkan nama dari A sampai Z
``` 
SELECT * FROM Mahasiswa
ORDER BY Nama ASC;
``` 

## SQL INTRO
SQL INTRO (Structured Query Language) bahasa standar untuk mengakses,memanipulasi basis data, menjadi standar dari American National Standards Institute (ANSI) pada tahun 1986,dan dari Organisasi Internasional untuk Standardisasi (ISO) di 1987.

### Yang bisa dilakukan SQL:
- SQL dapat menjalankan kueri terhadap database
- SQL dapat mengambil data dari database
- SQL dapat menyisipkan catatan ke dalam database
- SQL dapat memperbarui catatan dalam databese
- SQL dapat menghapus catatan dalam database
- SQL dapat membuat database baru
- SQL dapat membuat tabel baru dalam database
- SQL dapat membuat prosedur tersimpan dalam basis data
- SQL dapat membuat tampilan dalam database
- SQL dapat mengatur izin pada tabel, prosedur, dan tampilan

Meskipun SQL adalah standar ANSI/ISO ada berbagai versi bahasa SQL tersebut.Namun, agar sesuai dengan standar ANSI,semuanya mendukung setidaknya perintah utama (seperti,,,) dengan cara yang serupa. 

SELECT UPDATE 

DELETE INSERT WHERE

### Menggunakan SQL di Situs Web Anda
Untuk membangun situs web yang menampilkan data dari database,Anda perlu:
- Program basis data RDBMS (misal MS Access, SQL Server, My SQL)
- Untuk menggunakan bahasa scripting sisis server, seperti PHP atau ASP
- Untuk menggunakan SQL untuk mendapatkan data yang Anda inginkan
- Untuk menggunakan HTML/CSS untuk menata halaman

### RDBMS
RDBMS adalah singkatan dari Relational Database Management System. 
RDBMS adalah dasar bagi SQL, dan untuk semua sistem basis data modern seperti MS SQL Server, IBM DB2, Oracle, MySQL, dan Microsoft Access.

Data dalam RDBMS disimpan dalam objek basis data yang disebut tabel. Tabel adalah kumpulan entri data terkait yang terdiri dari kolom dan baris.

Lihat tabel "Pelanggan":

Kolom-kolom dalam tabel "Pelanggan" terdiri dari CustomerID, CustomerName, ContactName, Address, Kota, Kode Pos, dan Negara. Kolom adalah entitas vertikal dalam sebuah tabel.

Catatan, juga disebut baris, adalah setiap entri individual yang ada dalam sebuah tabel. Sebagai contoh, terdapat 91 catatan dalam tabel Pelanggan di atas. Sebuah rekor adalah sebuah entitas horizontal dalam sebuah tabel.

### 5 Contoh SQL INTRO:
1. Membuat database baru bernama Perpustakaan

``` CREATE DATABASE Perpustakaan;``` 

2. Me,buat tabel Buku dengan tiga kolom

``` 
CREATE TABLE Buku (
  ID_Buku INT,
  Judul VARCHAR(100)
  Penulis VARCHAR(50) 
);
``` 

3. Memasukkan data buku ke dalam tabel
``` 
INSERT INTO Buku (ID_Buku, Judul, Penulis)
VALUES (1, 'Hujan' , 'Tere Liye' );
``` 

4. Memperbarui nama penulis berdasarkan ID buku

``` 
UPDATE Buku
SET Penulis = 'Tere Liye'
WHERE ID_Buku = 1;
``` 

5. Menghapus data buku dengan ID 1

``` 
DELETE FROM Buku 
WHERE ID_Buku = 1;
``` 

## SQL SYNTAX
Sebagian besar tindakan yang perlu Anda lakukan pada database dilakukan dengan pernyataan SQL.Pernyataan SQL terdiri dari kata kunci yang mudah dipahami.Pernyataan SQL berikut memilih semua catatan dari tabel bernama "Customers":

Kata kunci SQL TIDAK sensitif huruf besar/kecil: sama dengan select SELECT

### Titik koma setelah Pernyataan SQL
Beberapa sistem basis data memerlukan titik koma di akhir setiap pernyataan SQL.
Titik koma adalah cara standar untuk memisahkan setiap pernyataan SQL dalam basis data sistem yang memungkinkan lebih dari satu pernyataan SQL dijalankan dalam satu panggilan yang sama ke server.Dalam tutorial ini, kita akan menggunakan titik koma di akhir setiap pernyataan SQL.

### Beberapa Perintah SQL Terpenting
- SELECT - mengekstrak data dari basis data
- UPDATE - memperbarui data dalam basis data
- DELETE - menghapus data dari basis data
- INSERT INTO - memasukkan data baru ke dalam basis data
- CREATE DATABASE - membuat basis data baru
- ALTER DATABASE - memodifikasi basis data
- CREATE TABLE - membuat tabel baru
- ALTER TABLE - memodifikasi tabel
- DROP TABLE - menghapus tabel
- CREATE INDEX - membuat indeks (kunci pencarian)
- DROP INDEX - menghapus indeks

### 5 Contoh  SQL SYNTAX:
1. SELECT, mengambil seluruh data dari tabel Buku

 ``` SELECT * FROM Buku;``` 

2. INSERT INTO, memasukkan data buku ke dalam tabel Buku

``` 
INSERT INTO Buku (ID_Buku, Judul, Penulis)
VALUES (2, 'Bumi', 'Tere Liye');
``` 

3. UPDATE, mengubah judul buku dengan ID 2
   
``` 
UPDATE Buku
SET Judul = 'Bumi Manusia'
WHERE ID_Buku = 2;
``` 

4. DELETE, menghapus data bedasarkan ID buku

``` 
DELETE FROM Buku 
WHERE ID_Buku = 2;
``` 
5. CREATE TABLE, membuat tabel Anggota dengan tiga kolom

``` 
CREATE TAVLE Anggota (
  ID_Anggota INT,
  Nama VARCHAR(100)
  Alamat VARCHAR(150)
);
``` 


