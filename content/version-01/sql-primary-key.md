---
date: 2026-12-28T09:00:00+07:00
title: "SQL Primary Key"
group: "SQL"
sorts: 58 
terms: "database"
owner: Susilawati
description: "Pengertian dan cara penggunaan primary key pada SQL sebagai identitas unik pada tabel."
---
## General
### 1. Pengertian SQL PRIMARY KEY (Kunci Utama)
Aturan `PRIMARY KEY` dalam SQL digunakan untuk mengidentifikasi setiap data secara unik dalam sebuah tabel database.
Aturan `PRIMARY KEY` memastikan bahwa setiap nilai harus berbeda (`UNIQUE`) dan tidak boleh bernilai `NULL` (`NOT NULL`).
Setiap tabel hanya dapat memiliki satu aturan `PRIMARY KEY`, tetapi dapat terdiri dari satu kolom atau gabungan beberapa kolom.
`PRIMARY KEY` juga menjadi acuan bagi `FOREIGN KEY` pada tabel lain untuk menjaga hubungan data antara dua tabel.

### 2. PRIMARY KEY pada CREATE TABLE
Perintah SQL berikut digunakan untuk membuat `PRIMARY KEY` pada kolom `ID` saat tabel `Persons` dibuat.
```sql
CREATE TABLE Persons (
    ID INT PRIMARY KEY,
    LastName VARCHAR(255) NOT NULL,
    FirstName VARCHAR(255),
    Age INT
);
```
#### PRIMARY KEY pada Beberapa Kolom
Untuk membuat aturan `PRIMARY KEY` tanpa nama khusus pada beberapa kolom, digunakan perintah berikut:
```sql
CREATE TABLE Persons (
    ID INT,
    LastName VARCHAR(255),
    FirstName VARCHAR(255),
    Age INT,
    PRIMARY KEY (ID, LastName)
);
```
Pada contoh tersebut, `PRIMARY KEY` terdiri dari gabungan dua kolom, yaitu `ID` dan `LastName`.

Untuk membuat aturan `PRIMARY KEY` dengan nama khusus pada beberapa kolom, digunakan perintah berikut:
```sql
CREATE TABLE Persons (
    ID INT,
    LastName VARCHAR(255),
    FirstName VARCHAR(255),
    Age INT,
    CONSTRAINT PK_Person PRIMARY KEY (ID, LastName)
);
```
Pada contoh tersebut, `PRIMARY KEY` diberi nama `PK_Person` dan menggunakan gabungan kolom `ID` dan `LastName`.

### 3. PRIMARY KEY pada ALTER TABLE
Perintah SQL berikut digunakan untuk menambahkan `PRIMARY KEY` pada kolom `ID` setelah tabel `Persons` dibuat.
```sql
ALTER TABLE Persons
ADD PRIMARY KEY (ID);
```
#### PRIMARY KEY pada Beberapa Kolom
Untuk menambahkan aturan `PRIMARY KEY` dengan nama khusus pada beberapa kolom, digunakan perintah berikut:
```sql
ALTER TABLE Persons
ADD CONSTRAINT PK_Person PRIMARY KEY (ID, LastName);
```
Saat menggunakan `ALTER TABLE` untuk menambahkan `PRIMARY KEY`, kolom yang dijadikan kunci utama harus sudah ditentukan sebagai `NOT NULL` ketika tabel dibuat.

### 4. Menghapus PRIMARY KEY
Untuk menghapus aturan `PRIMARY KEY`, digunakan perintah yang berbeda sesuai dengan sistem database.
#### SQL Server, Oracle, dan MS Access
```sql
ALTER TABLE Persons
DROP CONSTRAINT PK_Person;
```
#### MySQL
```sql
ALTER TABLE Persons
DROP PRIMARY KEY;
```
---
## Attribute
- `PRIMARY KEY`: kunci utama sebagai identitas unik pada setiap baris.
- `UNIQUE`: nilai harus unik (tidak boleh sama).
- `NOT NULL`: nilai tidak boleh kosong (`NULL`).
- `CONSTRAINT`: memberi nama resmi pada aturan `PRIMARY KEY`.
- `CREATE TABLE` dan `ALTER TABLE`: membuat tabel baru dan mengubah struktur tabel yang sudah ada.
- `DROP`: menghapus aturan `PRIMARY KEY` dari tabel. 
---
## Example
### code snipet 1: PRIMARY KEY pada CREATE TABLE
Membuat `PRIMARY KEY` pada kolom `ID` saat tabel dibuat:
```sql
CREATE TABLE Persons (
    ID int PRIMARY KEY,
    LastName varchar(100) NOT NULL,
    FirstName varchar(100),
    Age int
);
```
**Penjelasan:** Kode di atas digunakan untuk membuat tabel baru bernama `Persons` dengan empat kolom, yaitu `ID`, `LastName`, `FirstName`, dan `Age`. Dengan menambahkan kata kunci `PRIMARY KEY` langsung di samping tipe data kolom `ID`, sistem database akan membuat kolom tersebut sebagai identitas utama di setiap baris. Artinya, setiap nilai `ID` yang dimasukkan harus berbeda (unik) dan tidak boleh kosong (`NULL`). Kemudian untuk, `NOT NULL` pada `LastName` memastikan kolom nama belakang juga wajib diisi.

### code snipet 2: PRIMARY KEY pada Banyak Kolom (Tanpa Nama)
Membuat satu `PRIMARY KEY` dari gabungan dua kolom tanpa memberi nama aturan:
```sql
CREATE TABLE Persons (
    ID int,
    LastName varchar(100),
    FirstName varchar(100),
    Age int,
    PRIMARY KEY (ID, LastName)
);
```
**Penjelasan:** Pada contoh ini, `PRIMARY KEY` diletakkan di baris paling bawah dan tidak hanya bergantung pada satu kolom saja, tetapi gabungan dari dua kolom (`ID` dan `LastName`). Di dalam SQL, ini disebut *composite key*. Dengan aturan ini, suatu baris masih boleh memiliki nilai `ID` atau `LastName` yang sama selama kombinasi keduanya berbeda.

### code snipet 3: PRIMARY KEY pada Banyak Kolom
Membuat `PRIMARY KEY` dari gabungan dua kolom sekaligus memberinya nama aturan menggunakan `CONSTRAINT`:
```sql
CREATE TABLE Persons (
    ID int,
    LastName varchar(100),
    FirstName varchar(100),
    Age int,
    CONSTRAINT PK_Person PRIMARY KEY (ID, LastName)
);
```
**Penjelasan:** Cara kerjanya sama seperti contoh kedua, yaitu menggabungkan kolom `ID` dan `LastName` sebagai satu `PRIMARY KEY`. Bedanya di contoh ketiga menambahkan kata kunci `CONSTRAINT PK_Person` untuk memberi nama resmi pada aturan tersebut. 

### code snipet 4: PRIMARY KEY pada ALTER TABLE
Menambahkan `PRIMARY KEY` pada kolom `ID` untuk tabel yang sudah dibuat sebelumnya:
```sql
ALTER TABLE Persons
ADD PRIMARY KEY (ID);
```
**Penjelasan:** Kalau tabel `Persons` sudah telanjur dibuat sebelumnya tetapi belum memiliki `PRIMARY KEY`, tidak perlu menghapus dan membuat ulang tabelnya. Cukup gunakan perintah `ALTER TABLE` untuk memodifikasi struktur tabel, lalu diikuti `ADD PRIMARY KEY (ID)` untuk menetapkan kolom `ID` sebagai kunci utama.

### code snipet 5: PRIMARY KEY pada Banyak Kolom dengan ALTER TABLE
Menambahkan `PRIMARY KEY` bernama dari gabungan dua kolom pada tabel yang sudah ada:
```sql
ALTER TABLE Persons
ADD CONSTRAINT PK_Person PRIMARY KEY (ID, LastName);
```
**Penjelasan:** Perintah ini digunakan untuk menambahkan aturan `PRIMARY KEY` bernama `PK_Person` yang menggabungkan kolom `ID` dan `LastName` pada tabel `Persons` yang sudah ada. Saat menggunakan `ALTER TABLE` untuk menambahkan `PRIMARY KEY`, kolom-kolom yang dijadikan kunci harus sudah diatur sebagai `NOT NULL` ketika tabel pertama kali dibuat agar tidak terjadi *error*.

--- 
## Security and Privacy
Penggunaan `PRIMARY KEY` membantu menjaga keamanan data dengan mencegah masuknya data ganda atau kosong (`NULL`). Selain itu, untuk menjaga privasi, sebaiknya hindari memakai data pribadi seperti NIK, email, atau nomor HP sebagai `PRIMARY KEY` agar informasi tersebut tidak ikut tersebar di tabel lain. Lebih aman menggunakan ID angka buatan.

---
## Technical Summary
Saat sebuah kolom dijadikan `PRIMARY KEY`, database otomatis membuat indeks agar pencarian data menjadi lebih cepat dan memastikan tidak ada data yang dobel saat ada penambahan atau perubahan data.

---
## Spesifications
`PRIMARY KEY` termasuk ke dalam kategori aturan (*constraint*) pada SQL dengan kata kunci utama `PRIMARY KEY`, `CONSTRAINT`, `ALTER TABLE`, dan `DROP`.

---
## Compability
`PRIMARY KEY` didukung pada sistem database populer seperti MySQL, SQL Server, Oracle, dan MS Access. Perbedaannya hanya ada pada penulisan perintah saat menghapus aturan tersebut, misalnya MySQL memakai `DROP PRIMARY KEY`, sedangkan database lain umumnya memakai `DROP CONSTRAINT`.

---
## Reference
W3Schools. (n.d.). *SQL PRIMARY KEY Constraint*. Retrieved December 28, 2026, from https://www.w3schools.com/sql/sql_primarykey.asp

---
