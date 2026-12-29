# 1. Materi SQL


## 1.1. SQL HOME

**Sumber:** [https://www.w3schools.com/sql/](https://www.w3schools.com/sql/)

Halaman utama SQL memperkenalkan SQL sebagai bahasa standar untuk menyimpan, memanipulasi, dan mengambil data. W3Schools menyediakan editor online, contoh, latihan, dan referensi.


### Contoh 1 — Membaca semua pelanggan

```sql
SELECT * FROM Customers;
```

> Penjelasan: Mengambil semua kolom dan baris dari tabel Customers.


### Contoh 2 — Memilih kolom tertentu

```sql
SELECT CustomerName, City FROM Customers;
```

> Penjelasan: Hanya nama pelanggan dan kota yang ditampilkan.


### Contoh 3 — Menyaring data

```sql
SELECT * FROM Customers WHERE Country = 'Germany';
```

> Penjelasan: WHERE memilih pelanggan dari Germany.


### Contoh 4 — Mengurutkan hasil

```sql
SELECT CustomerName, Country FROM Customers ORDER BY Country;
```

> Penjelasan: Hasil diurutkan berdasarkan negarayg setelah


### Contoh 5 — Menghitung jumlah data

```sql
SELECT COUNT(*) AS total_pelanggan FROM Customers;
```

> Penjelasan: COUNT menghitung jumlah baris pelanggan.


## 1.2. SQL INTRO

**Sumber:** [https://www.w3schools.com/sql/sql_intro.asp](https://www.w3schools.com/sql/sql_intro.asp)

SQL adalah singkatan dari Structured Query Language. SQL digunakan untuk mengakses dan memanipulasi database, sedangkan RDBMS menyimpan data dalam tabel yang terdiri dari baris dan kolom.


### Contoh 1 — Membuat database

```sql
CREATE DATABASE sekolah;
```

> Penjelasan: Membuat database baru bernama sekolah.


### Contoh 2 — Membuat tabel

```sql
CREATE TABLE siswa (id INT PRIMARY KEY, nama VARCHAR(100), kelas VARCHAR(20));
```

> Penjelasan: Membuat tabel dengan kolom ID, nama, dan kelas.


### Contoh 3 — Menambah record

```sql
INSERT INTO siswa (id, nama, kelas) VALUES (1, 'Alya', 'X-RPL');
```

> Penjelasan: Menambahkan satu siswa.


### Contoh 4 — Memperbarui record

```sql
UPDATE siswa SET kelas = 'XI-RPL' WHERE id = 1;
```

> Penjelasan: Mengubah kelas siswa dengan id 1.


### Contoh 5 — Menghapus record

```sql
DELETE FROM siswa WHERE id = 1;
```

> Penjelasan: Menghapus baris tertentu dengan aman menggunakan WHERE.


## 1.3. SQL SYNTAX

**Sumber:** [https://www.w3schools.com/sql/sql_syntax.asp](https://www.w3schools.com/sql/sql_syntax.asp)

Sintaks SQL tersusun dari keyword dan nama tabel atau kolom. Keyword umumnya tidak membedakan huruf besar-kecil, tetapi W3Schools menulisnya dengan huruf kapital. Tanda titik koma digunakan sebagai pemisah statement.


### Contoh 1 — SELECT dasar

```sql
SELECT * FROM Customers;
```

> Penjelasan: SELECT * mengambil semua kolom dari Customers.


### Contoh 2 — INSERT INTO

```sql
INSERT INTO Customers (CustomerName, City) VALUES ('Budi', 'Bandung');
```

> Penjelasan: INSERT menambahkan data baru.


### Contoh 3 — UPDATE dengan kondisi

```sql
UPDATE Customers SET City = 'Jakarta' WHERE CustomerID = 1;
```

> Penjelasan: UPDATE hanya mengubah baris CustomerID 1.


### Contoh 4 — DELETE dengan kondisi

```sql
DELETE FROM Customers WHERE CustomerID = 5;
```

> Penjelasan: DELETE menghapus pelanggan dengan ID 5.


### Contoh 5 — Membuat index

```sql
CREATE INDEX idx_city ON Customers (City);
```

> Penjelasan: Index membantu pencarian berdasarkan City.



