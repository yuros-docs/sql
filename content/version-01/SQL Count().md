---
date: 2026-12-24T09:00:00+07:00
title: SQL Count()
group: SQL
sorts: 19
terms: query language
owner: Aliffia Fitri Syaqillah
description: Menghitung jumlah data atau baris dengan fungsi COUNT() pada SQL
---

## General
Fungsi COUNT() pada SQL: COUNT() adalah fungsi SQL yang digunakan untuk menghitung jumlah data atau baris (rows) yang sesuai dengan kriteria tertentu.

Sintaks COUNT():
```sql
SELECT COUNT(* | [DISTINCT] column_name)
FROM table_name
WHERE condition;
```
- Menggunakan COUNT(*): COUNT(*) digunakan untuk menghitung seluruh baris, termasuk baris yang memiliki nilai NULL.
- Menggunakan COUNT(column_name): digunakan untuk menghitung nilai yang tidak NULL pada kolom tertentu.
- Menggunakan DISTINCT: DISTINCT digunakan untuk menghitung nilai unik (tidak duplikat) yang tidak NULL.
- Menggunakan WHERE: WHERE digunakan untuk menentukan kondisi atau memilih data tertentu yang ingin dihitung.
- Menggunakan AS (Alias): AS digunakan untuk memberikan nama pada hasil penghitungan agar lebih mudah dipahami.
- COUNT() dengan GROUP BY: GROUP BY digunakan untuk mengelompokkan data yang memiliki kategori sama, kemudian COUNT() menghitung jumlah data dalam setiap kelompok.

## Attribute

| Informasi | Penjelasan |
| --- | --- |
| COUNT(*) | Menghitung semua baris, termasuk yang berisi NULL. |
| COUNT(column_name) | Mengabaikan nilai NULL pada kolom yang dihitung. |
| COUNT(DISTINCT column_name) | Mengabaikan nilai NULL dan hanya menghitung satu kali nilai yang sama. |

### Example
Contoh: sebuah toko memiliki daftar produk dan ingin mengetahui jumlah datanya tanpa menghitung satu per satu. Berikut tabel Products:

| ProductID | ProductName | SupplierID | CategoryID | Unit | Price |
| --- | --- | --- | --- | --- | --- |
| 1 | Laptop | 1 | 1 | 1 unit | 500 |
| 2 | Mouse | 2 | 2 | 1 piece | 25 |
| 3 | Keyboard | 2 | 2 | 1 piece | 45 |
| 4 | Monitor | 3 | 1 | 1 unit | 200 |
| 5 | Headset | 1 | 3 | 1 piece | 75 |

Keterangan:
- ProductID = ID produk.
- ProductName = Nama produk.
- SupplierID = ID pemasok.
- CategoryID = ID kategori.
- Unit = Satuan produk.
- Price = Harga produk.

## code snipet 1: COUNT(*)
```sql
SELECT COUNT(*)
FROM Products;
```
Hasil:

| COUNT(*) |
| --- |
| 5 |

Jadi, jumlah seluruh baris adalah 5.

## code snipet 2: COUNT(column_name)
```sql
SELECT COUNT(ProductName)
FROM Products;
```
Hasil:

| COUNT(ProductName) |
| --- |
| 5 |

Untuk melihat pengaruh nilai NULL, ubah salah satu data menjadi NULL:

```sql
UPDATE Products
SET ProductName = NULL
WHERE ProductName = 'Mouse';
```

Jika `SELECT COUNT(ProductName) FROM Products;` dijalankan kembali, hasilnya menjadi 4 karena nilai NULL tidak dihitung. Sementara itu, `COUNT(*)` tetap menghasilkan 5.

## code snipet 3: COUNT(DISTINCT column_name)
```sql
SELECT COUNT(DISTINCT Price)
FROM Products;
```

Hasil:
| COUNT(DISTINCT Price) |
| --- |
| 5 |

Hasilnya 5 karena kelima harga produk berbeda.

### code snipet 4: WHERE
Contoh: menghitung jumlah produk yang harganya lebih dari 100.
```sql
SELECT COUNT(ProductID)
FROM Products
WHERE Price > 100;
```
Hasil:

| COUNT(ProductID) |
| --- |
| 2 |

Produk yang memenuhi kondisi adalah Laptop dan Monitor.

## code snipet 5: AS (Alias)
```sql
SELECT COUNT(*) AS [Number of records]
FROM Products;
```

Hasil:

| Number of records |
| --- |
| 5 |

## code snipet 6: GROUP BY
Contoh: menghitung jumlah produk pada setiap kategori.
```sql
SELECT COUNT(*) AS [Number of records], CategoryID
FROM Products
GROUP BY CategoryID;
```
Hasil:

| Number of records | CategoryID |
| --- | --- |
| 2 | 1 |
| 2 | 2 |
| 1 | 3 |

Kategori 1 dan 2 masing-masing memiliki 2 produk, sedangkan kategori 3 memiliki 1 produk.

## Security and Privacy
SQL COUNT() hanya menghitung data dan tidak mengubah isi tabel. Namun, perintah UPDATE pada contoh di atas mengubah data, sehingga sebaiknya hanya dijalankan pada data latihan. Akses terhadap tabel juga sebaiknya dibatasi untuk pengguna yang berwenang.

## Technical Summary
SQL COUNT() tidak memiliki ringkasan teknis khusus.

## Spesifications
SQL COUNT() tidak memiliki spesifikasi teknis khusus.

## Compability
SQL COUNT() dapat digunakan pada berbagai sistem database, seperti MySQL, MariaDB, PostgreSQL, SQL Server, dan SQLite. Penulisan alias dengan tanda `[ ]` dapat digunakan di SQL Server dan SQLite, sedangkan MySQL dan MariaDB umumnya menggunakan backtick, dan PostgreSQL menggunakan tanda kutip ganda.

## Reference
W3Schools. (n.d.). *SQL COUNT() function*. https://www.w3schools.com/sql/sql_count.asp
