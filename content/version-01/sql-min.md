---
date: 2026-12-26 T 22:29:00 + 07:00
title: "sql-min"
group: sql
sorts: 17
terms: query language
owner: Anggita Nur Azzahra
description: "dokumentasi fungsi SQL MIN() untuk mencari nilai terkecil dalam suatu kolom"
---

## General
MAX() itu fungsi di SQL buat cari nilai paling besar di suatu kolom. Bisa dipakai untuk angka, teks, atau tanggal. Kalau teks, yang diambil urutan paling akhir. Kalau tanggal, yang diambil paling baru.

Disebut fungsi agregat karena banyak baris diringkas jadi satu nilai. Misalnya ada banyak harga barang, MAX() cukup mengembalikan satu harga yang paling mahal. Kalau dipasangkan dengan GROUP BY, hasilnya satu nilai untuk tiap kelompok.

Cara pakainya, tulis MAX(nama_kolom) setelah SELECT, lalu sebutkan tabelnya di FROM. Kalau cuma mau mencari di data tertentu, tambahkan WHERE. Kolom hasilnya bisa diberi nama pakai AS, misalnya HighestPrice, supaya gampang dibaca. Kalau dipakai di kolom tanggal seperti BirthDate, hasilnya tanggal paling baru. Kalau mau nilai terbesar di tiap kategori, gabungkan dengan GROUP BY.

## Attribute
Bentuk dasar penulisannya seperti ini
```
SELECT MIN(nama_kolom)
FROM nama_tabel
WHERE kondisi;
```
- nama_kolom adalah kolom yang mau dicari nilai terkecilnya
- nama_tabel adalah sumber datanya
- WHERE sifatnya opsional untuk menyaring baris.
- Selain itu, AS bisa dipakai untuk memberi nama pada kolom hasil
- sedangkan GROUP BY dipakai untuk mencari nilai terkecil di tiap kelompok.
## Example
contoh di bawah memakai tabel `Products` dan `Employees`.

| ProductID | ProductName | CategoryID | Price |
|---|---|---|---|
| 1 | daging ayam | 1 | 18.000 |
| 2 | daging ikan | 1 | 19.000 |
| 3 | daging sapi | 2 | 10.000 |
| 4 | daging kerbau | 2 | 22.000 |
| 5 | daging cumi | 2 | 21.350 |

###  code snipet 1
Mencari harga termurah. Untuk lima baris di atas, hasilnya 10.000.
 
```sql
SELECT MIN(Price)
FROM Products;
```
###  code snipet 2

Memberi nama kolom hasil dengan `AS` supaya lebih mudah dibaca.
 
```sql
SELECT MIN(Price) AS SmallestPrice
FROM Products;
```

###  code snipet 3

encari harga termurah khusus kategori 1. Hasilnya 18.00.
 
```sql
SELECT MIN(Price) AS SmallestPrice
FROM Products
WHERE CategoryID = 1;
```

###  code snipet 4

Mencari tanggal lahir paling awal, artinya milik karyawan tertua.
 
```sql
SELECT MIN(BirthDate) AS EarliestBirthDate
FROM Employees;
```

###  code snipet 5

Mencari harga termurah di tiap kategori. Untuk data di atas, kategori 1 menghasilkan 18.000 dan kategori 2 menghasilkan 10.000.
 
```sql
SELECT CategoryID, MIN(Price) AS SmallestPrice
FROM Products
GROUP BY CategoryID;
```

## Security and Privacy

`MIN()` hanya membaca data dan tidak mengubah isi tabel. Walaupun begitu, hasilnya tetap bisa membocorkan informasi sensitif, misalnya gaji terendah atau tanggal lahir, jadi hak akses `SELECT` perlu dibatasi. Kalau nilai pada `WHERE` berasal dari masukan pengguna, sebaiknya pakai *parameterized query* untuk mencegah SQL injection.

## Technical Summary

`MIN()` mengabaikan nilai `NULL`. Kalau tidak ada baris yang cocok, atau semua nilainya `NULL`, hasil query tanpa `GROUP BY` adalah `NULL`. Kolom biasa yang ditampilkan bersama `MIN()` umumnya harus dicantumkan di `GROUP BY`. Index pada kolom yang dicari dapat membantu mempercepat query.


## Spesifications

`MIN()` merupakan bagian dari standar SQL (ISO/IEC 9075) dalam kelompok fungsi agregat, bersama `MAX()`, `COUNT()`, `SUM()`, dan `AVG()`. Urutan perbandingan teks mengikuti pengaturan *collation* pada database.

## Compability

| Database | Mendukung MIN() | Catatan |
|---|---|---|
| MySQL | Ya | Fungsi agregat bawaan |
| MariaDB | Ya | Fungsi agregat bawaan |
| PostgreSQL | Ya | Fungsi agregat bawaan |
| SQL Server | Ya | Tidak bisa untuk kolom bertipe `bit` |
| Oracle | Ya | Fungsi agregat bawaan |
| SQLite | Ya | Jika diberi dua argumen atau lebih, bekerja sebagai fungsi skalar |

## Reference

list of reference for documentation compilation, Use APA Style of citation
- Microsoft. (n.d.). *MIN (Transact-SQL)*. Microsoft Learn. https://learn.microsoft.com/en-us/sql/t-sql/functions/min-transact-sql
- Oracle. (n.d.). *Aggregate function descriptions*. MySQL. https://dev.mysql.com/doc/refman/8.4/en/aggregate-functions.html
- PostgreSQL Global Development Group. (n.d.). *Aggregate functions*. https://www.postgresql.org/docs/current/functions-aggregate.html
- SQLite. (n.d.). *Built-in aggregate functions*. https://www.sqlite.org/lang_aggfunc.html
- W3Schools. (n.d.). *SQL MIN() function*. https://www.w3schools.com/sql/sql_min.asp
