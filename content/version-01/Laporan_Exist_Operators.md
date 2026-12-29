---
date: 2026-12-29
title: SQL, Exists Operator
group: SQL
sorts: 38
terms: Programing
owner: Muhammad Taqy Asyam 
description: Dokumentasi SQL bagian Exists Operator . Berisi fitur-fitur/properti yang dimiliki   serta penjelasan dan juga contoh.
---

## General
Operator ini Exist digunakan dalam Where untuk memeriksa apakah subkueri mengembalikan baris apa pun. Operator ini Exist bernilai TRUE jika subkueri mengembalikan setidaknya satu baris, dan FALSE jika sebaliknya.
Sintaks EXISTS
SELECT column_name(s)
FROM table_name
WHERE EXISTS (subquery);

## Attribute
Contain attribute of documentation

## Example
Conain of example of code

###  code snipet 1
Mencari distributor dnegan harga produk dibawah 7

SELECT DistributorName
FROM Distributors
WHERE EXISTS (
  SELECT ProductName
  FROM Products
  WHERE Products.DistributorID = Distributors.distributorID AND Price < 7
);

###  code snipet 2
Mencari Supplier dengan harga produk = 22

SELECT SupplierName
FROM Suppliers
WHERE EXISTS (
  SELECT ProductName
  FROM Products
  WHERE Products.SupplierID = Suppliers.supplierID AND Price = 22
);

###  code snipet 3
Mencari murid dengan nilai > 80

SELECT StudentName
FROM Students
WHERE EXISTS (
  SELECT TeacherName
  FROM Teachers
  WHERE Students.StudentID = Students.studentID AND Score > 80
);
  
###  code snipet 4
Mencari Produk yang scorenya lebih dari 9

  SELECT CustomerName
FROM Customers
WHERE EXISTS (
  SELECT ProductName
  FROM Products
  WHERE Products.CustomerID = Customers.customerID AND ProductsScore > 9
);

###  code snipet 5
Mencari Supplier dengan harga produk < 17

SELECT SupplierName
FROM Suppliers
WHERE EXISTS (
  SELECT ProductName
  FROM Products
  WHERE Products.SupplierID = Suppliers.supplierID AND Price < 17
);
  
## Technical Summary
Contain of information about technical things

## Spesifications
Contain of information about technology spesification

## Compability
Contain of compability of subject to another technology, using table for this kind of informtion.
Tidak ditemukan 
## Reference
list of reference for documentation compilation, Use APA Style of citation
- W3Schools SQL EXISTS : https://www.w3schools.com/sql/sql_exists.asp
