---
date: 2026-12-28T09:00:00+07:00
title: "SQL Foreign Key"
group: "SQL"
sorts: 59
terms: "database"
owner: "Susilawati"
description: "Fungsi dan cara penggunaan Foreign Key pada SQL."
---

## General
### 1. Pengertian SQL FOREIGN KEY
`FOREIGN KEY` (kunci asing) adalah aturan dalam SQL yang digunakan untuk menghubungkan data antara dua tabel database. 
`FOREIGN KEY` merupakan kolom dalam suatu tabel yang mengacu pada `PRIMARY KEY` di tabel lain. Tabel yang memiliki `FOREIGN KEY` disebut tabel anak (*child table*), sedangkan tabel yang memiliki `PRIMARY KEY` sebagai acuan disebut tabel induk (*parent table*).
Aturan `FOREIGN KEY` mencegah masuknya data yang tidak sesuai karena nilai yang digunakan harus sudah ada dalam tabel induk. Aturan ini juga mencegah penghapusan data pada tabel induk jika data tersebut masih digunakan dalam tabel anak.

### 2. Contoh Hubungan Dua Tabel
Misalnya terdapat dua tabel, yaitu `Persons` dan `Orders`.

**Tabel Persons**
| PersonID | LastName | FirstName | Age |
|---|---|---|---|
| 1 | Hansen | Ola | 30 |
| 2 | Svendson | Tove | 23 |

**Tabel Orders**
| OrderID | OrderNumber | PersonID |
|---|---|---|
| 3 | 22456 | 2 |
| 4 | 24562 | 1 |

Kolom `PersonID` pada tabel `Persons` merupakan `PRIMARY KEY`.
Sementara itu, kolom `PersonID` pada tabel `Orders` merupakan `FOREIGN KEY` yang mengacu pada kolom `PersonID` di tabel `Persons`.

### 3. FOREIGN KEY pada CREATE TABLE
Perintah SQL berikut digunakan untuk membuat `FOREIGN KEY` pada kolom `PersonID` saat tabel `Orders` dibuat.
```sql
CREATE TABLE Orders (
    OrderID INT PRIMARY KEY,
    OrderNumber INT NOT NULL,
    PersonID INT,
    CONSTRAINT fk_Person
    FOREIGN KEY (PersonID)
    REFERENCES Persons (PersonID)
);
```
Kolom `PersonID` menjadi `FOREIGN KEY` yang mengacu pada kolom `PersonID` dalam tabel `Persons`.

### 4. FOREIGN KEY pada ALTER TABLE
Perintah SQL berikut digunakan untuk menambahkan `FOREIGN KEY` pada kolom `PersonID` setelah tabel `Orders` dibuat.
```sql
ALTER TABLE Orders
ADD CONSTRAINT fk_Person
FOREIGN KEY (PersonID)
REFERENCES Persons (PersonID);
```
Perintah `ALTER TABLE` digunakan untuk menambahkan aturan `FOREIGN KEY` pada tabel yang sudah dibuat.

### 5. Menghapus FOREIGN KEY
Untuk menghapus aturan `FOREIGN KEY`, digunakan perintah yang berbeda sesuai dengan sistem database.
#### SQL Server, Oracle, dan MS Access
```sql
ALTER TABLE Orders
DROP CONSTRAINT fk_Person;
```
#### MySQL
```sql
ALTER TABLE Orders
DROP FOREIGN KEY fk_Person;
```
Perintah tersebut digunakan untuk menghapus aturan `FOREIGN KEY` tanpa menghapus tabelnya.

## Attribute
- `FOREIGN KEY`: kunci asing yang menghubungkan kolom satu tabel ke `PRIMARY KEY` tabel lain.
- `REFERENCES`: menunjuk tabel induk dan kolom tujuan yang dijadikan acuan.
- `CONSTRAINT`: memberi nama resmi pada aturan `FOREIGN KEY`.
- `CREATE TABLE` dan `ALTER TABLE`: membuat tabel baru dan mengubah struktur tabel yang sudah ada.
- `DROP`: menghapus aturan `FOREIGN KEY` dari tabel.

## Example
### 1. FOREIGN KEY pada CREATE TABLE
```sql
CREATE TABLE Orders (
    OrderID int PRIMARY KEY,
    OrderNumber int NOT NULL,
    PersonID int,
    CONSTRAINT fk_Person
    FOREIGN KEY (PersonID)
    REFERENCES Persons(PersonID)
);
```
### 2. FOREIGN KEY pada ALTER TABLE
```sql
ALTER TABLE Orders
ADD CONSTRAINT fk_Person
FOREIGN KEY (PersonID)
REFERENCES Persons(PersonID);
```
### 3. Drop FOREIGN KEY (SQL Server / Oracle / MS Access)
```sql
ALTER TABLE Orders
DROP CONSTRAINT fk_Person;
```
### 4. Drop FOREIGN KEY (MySQL)
```sql
ALTER TABLE Orders
DROP FOREIGN KEY fk_Person;
```
### 5. Contoh Struktur Tabel Induk (Persons)
```sql
CREATE TABLE Persons (
    PersonID int PRIMARY KEY,
    LastName varchar(255),
    FirstName varchar(255),
    Age int
);
```
## Security and Privacy
`FOREIGN KEY` menjaga integritas data dengan menolak input nilai yang tidak ada di tabel induk dan mencegah penghapusan data induk yang masih terhubung dengan tabel anak.

---

## Technical Summary
`FOREIGN KEY` digunakan untuk membuat relasi antar tabel menggunakan `CREATE TABLE`, menambahkannya dengan `ALTER TABLE`, dan menghapusnya dengan `DROP`.

---

## Compability
Didukung oleh SQL Server, Oracle, MS Access, dan MySQL. Perbedaannya ada pada perintah hapus:
- **SQL Server / Oracle / MS Access:** `DROP CONSTRAINT`
- **MySQL:** `DROP FOREIGN KEY`

---

## Referensi
W3Schools. (n.d.). *SQL FOREIGN KEY Constraint*. Retrieved December 28, 2026, from https://www.w3schools.com/sql/sql_foreignkey.asp

---

