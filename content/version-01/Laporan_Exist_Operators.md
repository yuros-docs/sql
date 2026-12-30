---
date: 2026-12-29T09:00:00+07:00
title: SQL, Exists Operator
group: SQL
sorts: 38
terms: Database
owner: Muhammad Taqy Asyam 
description: Dokumentasi SQL bagian Exists Operator . Berisi fitur-fitur/properti yang dimiliki   serta penjelasan dan juga contoh.
---

## General
Operator Exist digunakan dalam Where untuk memeriksa apakah subkueri mengembalikan baris apa pun. Operator ini Exist bernilai TRUE jika subkueri mengembalikan setidaknya satu baris, dan FALSE jika sebaliknya.
Sintaks EXISTS
SELECT column_name(s)
FROM table_name
WHERE EXISTS (subquery);

## Attribute
- EXISTS : digunakan dalam Where untuk memeriksa apakah subkueri mengembalikan baris apa pun

## Example

###  Code Snipet 1 : Mencari distributor dnegan harga produk dibawah 7
```
SELECT DistributorName
FROM Distributors
WHERE EXISTS (
  SELECT ProductName
  FROM Products
  WHERE Products.DistributorID = Distributors.distributorID AND Price < 7
);
```
###  Code Snipet 2 : Mencari Supplier dengan harga produk = 22
```
SELECT SupplierName
FROM Suppliers
WHERE EXISTS (
  SELECT ProductName
  FROM Products
  WHERE Products.SupplierID = Suppliers.supplierID AND Price = 22
);
```
###  Code Snipet 3 : Mencari murid dengan nilai > 80
```
SELECT StudentName
FROM Students
WHERE EXISTS (
  SELECT TeacherName
  FROM Teachers
  WHERE Students.StudentID = Students.studentID AND Score > 80
);
```
###  Code Snipet 4 : Mencari Produk yang scorenya lebih dari 9
```
  SELECT CustomerName
FROM Customers
WHERE EXISTS (
  SELECT ProductName
  FROM Products
  WHERE Products.CustomerID = Customers.customerID AND ProductsScore > 9
);
```
###  code snipet 5 : Mencari Supplier dengan harga produk < 17
```
SELECT SupplierName
FROM Suppliers
WHERE EXISTS (
  SELECT ProductName
  FROM Products
  WHERE Products.SupplierID = Suppliers.supplierID AND Price < 17
);
```
## Security and Privacy 
- Prinsip Least Privilege : Memastikan bahwa akun database yang digunakan pada aplikasi hanya memiliki izin SELECT pada tabel dan kolom yang benar-benar dibutuhkan.
- Pasang  rate limiter : Memasang rate limiter pada endpoint API yang menjalankan kueri EXISTS untuk mencegah skrip otomatis melakukan serangan tebakan ataupun membanjiri beban CPU database.

## Technical Summary
- Evaluasi Short-Circuit: Mesin database berhenti memindai tabel di dalam subquery EXISTS segera setelah menemukan satu baris pertama yang memenuhi kondisi korelasi, tanpa menghitung total baris yang cocok maupun mengambil nilai kolomnya.

## Spesifications
-
## Compability
| Versi | Dukungan | Keterangan|
| ----------- | ----------- | ----------- |
| MySQL | Didukung  | WHERE EXISTS (SELECT 1 FROM ...) didukung sejak versi tersebut |

## Reference
- W3Schools. (2026). SQL EXISTS. https://www.w3schools.com/sql/sql_exists.asp
- RumahWeb. (2026). Belajar SQL Database Bagian 16, User dan Hak Akses. https://share.google/mwfRTSf3CMh1T3imy
