---
date: 2026-12-28T22:24:35+07:00
title: sql-max
group: sql
sorts: 18
terms: query language
owner: Anggita Nur Azzahra
description: Dokumentasi fungsi SQL MAX() untuk mencari nilai terbesar dalam suatu kolom
---
 
## General
 
`MAX()` adalah fungsi agregat di SQL yang aku pakai untuk mencari nilai paling besar dari sebuah kolom. Fungsi ini bisa dipakai pada data angka, teks, dan tanggal. Pada angka, hasilnya angka tertinggi. Pada teks, hasilnya teks yang berada di urutan paling akhir. Pada tanggal, hasilnya tanggal yang paling baru.
 
## Attribute
 
Bentuk dasar penulisannya kaya gini:
 
```sql
SELECT MAX(nama_kolom)
FROM nama_tabel
WHERE kondisi;
```
 
- `nama_kolom` adalah kolom yang mau dicari nilai terbesarnya
- `nama_tabel` adalah sumber datanya
- `WHERE` sifatnya opsional untuk menyaring baris.
- `AS` bisa dipakai untuk memberi nama pada kolom hasil,
- `GROUP BY` dipakai untuk mencari nilai terbesar di tiap kelompok.
 
## Example
 
Contoh di bawah memakai tabel `Products` dan `Employees`.
 
| ProductID | ProductName | CategoryID | Price |
|---|---|---|---|
| 1 | daging ayam | 1 | 18.000 |
| 2 | daging ikan | 1 | 19.000 |
| 3 | daging sapi | 2 | 10.000 |
| 4 | daging kerbau | 2 | 22.000 |
| 5 | daging cumi | 2 | 21.350 |
 
### Code snippet 1
 
Mencari harga termahal. Untuk lima baris di atas, hasilnya 22.000.
 
```sql
SELECT MAX(Price)
FROM Products;
```
 
### Code snippet 2
 
Memberi nama kolom hasil dengan `AS` supaya lebih mudah dibaca.
 
```sql
SELECT MAX(Price) AS HighestPrice
FROM Products;
```
 
### Code snippet 3
 
Mencari harga termahal khusus kategori 1. Hasilnya 19.000.
 
```sql
SELECT MAX(Price) AS HighestPrice
FROM Products
WHERE CategoryID = 1;
```
 
### Code snippet 4
 
Mencari tanggal lahir paling akhir, artinya milik karyawan termuda.
 
```sql
SELECT MAX(BirthDate) AS LatestBirthDate
FROM Employees;
```
 
### Code snippet 5
 
Mencari harga termahal di tiap kategori. Untuk data di atas, kategori 1 menghasilkan 19.000 dan kategori 2 menghasilkan 22.000.
 
```sql
SELECT CategoryID, MAX(Price) AS HighestPrice
FROM Products
GROUP BY CategoryID;
```
 
## Security and Privacy
 
`MAX()` hanya membaca data dan tidak mengubah isi tabel. Walaupun begitu, hasilnya tetap bisa membocorkan informasi sensitif, misalnya gaji tertinggi, jadi hak akses `SELECT` perlu dibatasi. Kalau nilai pada `WHERE` berasal dari masukan pengguna, sebaiknya pakai *parameterized query* untuk mencegah SQL injection.
 
## Technical Summary
 
`MAX()` mengabaikan nilai `NULL`. Kalau tidak ada baris yang cocok, atau semua nilainya `NULL`, hasil query tanpa `GROUP BY` adalah `NULL`. Kolom biasa yang ditampilkan bersama `MAX()` umumnya harus dicantumkan di `GROUP BY`. Index pada kolom yang dicari dapat membantu mempercepat query.
 
## Specifications
 
`MAX()` merupakan bagian dari standar SQL (ISO/IEC 9075) dalam kelompok fungsi agregat, bersama `MIN()`, `COUNT()`, `SUM()`, dan `AVG()`. Urutan perbandingan teks mengikuti pengaturan *collation* pada database.
 
## Compatibility
 
| Database | Mendukung MAX() | Catatan |
|---|---|---|
| MySQL | Ya | Fungsi agregat bawaan |
| MariaDB | Ya | Fungsi agregat bawaan |
| PostgreSQL | Ya | Fungsi agregat bawaan |
| SQL Server | Ya | Tidak bisa untuk kolom bertipe `bit` |
| Oracle | Ya | Fungsi agregat bawaan |
| SQLite | Ya | Jika diberi dua argumen atau lebih, bekerja sebagai fungsi skalar |
 
## Reference
 
- Microsoft. (n.d.). *MAX (Transact-SQL)*. Microsoft Learn. https://learn.microsoft.com/en-us/sql/t-sql/functions/max-transact-sql
- Oracle. (n.d.). *Aggregate function descriptions*. MySQL. https://dev.mysql.com/doc/refman/8.4/en/aggregate-functions.html
- PostgreSQL Global Development Group. (n.d.). *Aggregate functions*. https://www.postgresql.org/docs/current/functions-aggregate.html
- SQLite. (n.d.). *Built-in aggregate functions*. https://www.sqlite.org/lang_aggfunc.html
- W3Schools. (n.d.). *SQL MAX() function*. https://www.w3schools.com/sql/sql_max.asp
 
