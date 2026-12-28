---
date: 2026-12-29
title: "SQL Create Table"
group: "SQL"
sorts: 1
terms: "programing"
owner: "Mutia Irzaini Rahma"
description: "Dokumentasi lengkap mengenai pernyataan SQL CREATE TABLE untuk membuat tabel baru dalam basis data."
---

## General
Pernyataan `CREATE TABLE` adalah perintah dalam kelompok *Data Definition Language* (DDL) pada SQL yang digunakan untuk membuat tabel baru di dalam basis data. Tabel terdiri dari baris dan kolom; setiap kolom harus didefinisikan nama dan tipe datanya (seperti `varchar`, `integer`, `date`, dan lain-lain) saat tabel dibuat.

## Attribute
Berikut adalah atribut dan parameter utama yang digunakan dalam pernyataan `CREATE TABLE`:
- **table_name**: Nama unik untuk tabel yang akan dibuat di dalam skema atau basis data.
- **column1, column2, ...**: Nama kolom-kolom yang akan menjadi bagian dari tabel.
- **datatype**: Tipe data yang menentukan jenis nilai yang dapat disimpan dalam kolom (misal: `INT`, `VARCHAR(255)`, `DATE`).
- **constraint** *(opsional)*: Aturan yang diterapkan pada kolom atau tabel untuk menjaga integritas data (misal: `PRIMARY KEY`, `NOT NULL`, `UNIQUE`, `FOREIGN KEY`).

## Example
Berikut adalah 5 contoh pendek penggunaan pernyataan `CREATE TABLE`:

### code snipet 1
Membuat tabel dasar bernama `Persons` dengan kolom data pribadi:
```sql
CREATE TABLE Persons (
    PersonID int,
    LastName varchar(255),
    FirstName varchar(255),
    City varchar(255)
);
```

### code snipet 2
Membuat tabel dengan batasan `NOT NULL` dan `PRIMARY KEY`:
```sql
CREATE TABLE Users (
    UserID int NOT NULL PRIMARY KEY,
    Username varchar(100) NOT NULL,
    Email varchar(100)
);
```

### code snipet 3
Membuat tabel baru menggunakan salinan struktur dan data dari tabel lain (`CREATE TABLE AS`):
```sql
CREATE TABLE TestTable AS
SELECT customername, contactname
FROM customers;
```

### code snipet 4
Membuat tabel dengan nilai bawaan (`DEFAULT`) pada kolom:
```sql
CREATE TABLE Orders (
    OrderID int NOT NULL,
    OrderNumber int NOT NULL,
    OrderDate date DEFAULT CURRENT_DATE
);
```

### code snipet 5
Membuat tabel hanya jika tabel dengan nama tersebut belum ada (`IF NOT EXISTS`):
```sql
CREATE TABLE IF NOT EXISTS Products (
    ProductID int PRIMARY KEY,
    ProductName varchar(100),
    Price decimal(10, 2)
);
```

## Security and Privacy
- **Hak Akses (Least Privilege)**: Batasi izin `CREATE` hanya untuk akun administrator basis data (DBA) atau pengguna yang berwenang guna mencegah pembuatan tabel tidak sah atau penyalahgunaan ruang penyimpanan.
- **Perlindungan Data Sensitif**: Saat mendefinisikan kolom untuk data sensitif (seperti kata sandi atau informasi pribadi), pastikan skema mendukung enkripsi atau *hashing* di tingkat aplikasi maupun basis data.
- **SQL Injection**: Jangan pernah menyusun nama tabel atau kolom secara dinamis langsung dari input pengguna tanpa validasi ketat.

## Technical Summary
`CREATE TABLE` mendaftarkan metadata tabel baru ke dalam kamus data (*data dictionary*) atau katalog sistem RDBMS. Operasi ini bersifat DDL sehingga di banyak sistem basis data (seperti MySQL dan Oracle), perintah ini akan melakukan *implicit commit* terhadap transaksi yang sedang berjalan.

## Spesifications
- **Kategori Perintah**: DDL (*Data Definition Language*)
- **Sintaks Standar**: `CREATE TABLE table_name (column1 datatype, column2 datatype, ...);`
- **Efek Transaksi**: *Auto-commit* pada sebagian besar RDBMS (kecuali PostgreSQL yang mendukung DDL transaksional).
- **Standar SQL**: Didukung sejak SQL-86 / ANSI SQL.

## Compability
| Sistem Basis Data (RDBMS) | Dukungan Standar | Catatan Kompatibilitas |
| :--- | :---: | :--- |
| MySQL / MariaDB | Ya | Mendukung klausa `IF NOT EXISTS` dan pemilihan *storage engine* (`ENGINE=InnoDB`). |
| PostgreSQL | Ya | Mendukung `CREATE TABLE` di dalam blok transaksi (`BEGIN ... COMMIT`). |
| SQL Server (MSSQL) | Ya | Tidak menggunakan `IF NOT EXISTS` langsung; biasanya dicek via `OBJECT_ID`. |
| Oracle Database | Ya | Mendukung `CREATE TABLE` standar; klausa `IF NOT EXISTS` tersedia di Oracle 23c. |
| SQLite | Ya | Sistem tipe data bersifat dinamis (*type affinity*). |

## Reference
- W3Schools. (n.d.). *SQL CREATE TABLE Statement*. Diakses pada 29 Desember 2026, dari https://www.w3schools.com/sql/sql_create_table.asp
- International Organization for Standardization. (2023). *ISO/IEC 9075-2: Information technology — Database languages — SQL — Part 2: Foundation*.
