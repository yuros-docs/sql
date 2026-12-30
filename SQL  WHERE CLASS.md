---
date: 2026-12-28
title: SQL WHERE
group: SQL
sorts: 6
terms: WHERE
owner: SITI NUR HANIFAH
description: Dokumentasi mengenai penggunaan operator WHERE dalam SQL
---

## General
SQL WHERE adalah sebuah operator yang digunakan untuk memilih data yang didasarkan pada kondisi atau tipe tertentu, dengan cara mengambil baris data yang sudah ditentukan.

### 2. Sintaks SQL WHERE

SELECT column1 and column2 ...
FROM table_name
WHERE condition

Keterangan:
- SELECT : digunakan untuk menentukan kolom yang ingin ditampilkan
- FROM : digunakan untuk menentukan tabel yang akan dicari
- WHERE : digunakan untuk memberikan kondisi pencarian

## Attribute
Ada beberapa hal yang bisa diperhatikan dalam penggunaan operator WHERE:

1. operator WHERE bisa digunakan untuk memilih databerdasarkan tabel yang didasarkan oleh kondisi
2. menuliskan unsur WHERE hanya pada data yang sudah sesuai dengan data yang diccari
3. operator WHERE bisa digunakan untuk membandingkan nilai, kaya `=`, `>`, `<`.
4. operator WHERE bisa juga digabung sama OR dan AND
## Example

###  Contoh 1
```
SELECT
    CustomerID,
    CustomerName,
    ContactName,
    Address,
    City,
    Country
FROM Customers
WHERE CustomerName IN (
    'Alfreds Futterkiste',
    'Ana Trujillo Emparedados y helados',
    'Antonio Moreno Taquería',
    'Around the Horn',
    'Berglunds snabbköp'
)
ORDER BY CustomerName ASC;
```
###  Contoh 2
Menggunakan pelanggan dari beberapa negara
```
SELECT
    CustomerID,
    CustomerName,
    ContactName,
    Address,
    City,
    Country
FROM Customers
WHERE CustomerName LIKE 'A%'
ORDER BY CustomerName ASC;
```
###  Contoh 3
Mencari data yg kosong
```
SELECT *
SELECT *
FROM Customers
WHERE PostalCode IS NULL;
```
###  Contoh 4
Mencari nama berdasarkan akhiran
```
SELECT *
FROM Customers
WHERE CustomerName LIKE '%a';
```
###  Contoh 5
Mengurutkan hasil yang sudah disaring
```
SELECT CustomerName, City
FROM Customers
WHERE Country = 'Brazil'
ORDER BY CustomerName;
```
## Security and Privacy
operator WHERE  digunakan buat nyaring data berdasarkan beberapa kondisi. Tapi, tidak mengatur hak akses database. 

## Spesifications
tidak ada spesifikasi khusus

## Compability
Operator WHERE adalah bagian dari SQL standar, jadi operator tersebut bisa dipakai di MySQL, PostgreSQL, SQL Server, Oracle, dan SQLite.

## Reference
1. [SQL WHERE Clause (W3Schools)](https://www.w3schools.com/sql/sql_where.asp)
