---
date: 2026-12-29
title: SQL Subquery
group: SQL
sorts: 37
terms: Programing
owner: Muhammad Taqy Asyam 
description: Dokumentasi SQL bagian Subquery. Berisi fitur-fitur/properti yang dimiliki SQL bagian Subquery serta penjelasan dan juga contoh.
---

## General
Subkueri adalah kueri yang berada di dalam kueri lain. Subkueri ditulis di dalam tanda kurung ( ).Subkueri dijalankan terlebih dahulu, dan kueri luar menggunakan hasilnya.

## Attribute:
- :
## Example
###  Code Snipet 1
- Subqueries dalam Klausa WHERE:
  
SELECT ProductName, Price
FROM Products
WHERE Price < (SELECT AVG(Price) FROM Products);

###  Code Snipet 2
- Subqueries dalam Klausa WHERE dengan Operator IN:
  
SELECT ProductName
FROM Products
WHERE DistributorID IN (
  SELECT DistributorID
  FROM Distributor 
  WHERE Country = 'China'
);

###  Code Snipet 3
- Subqueries dalam Klausa SELECT:
  
SELECT ProductName, Price,
  (SELECT AVG(Price) FROM Products) AS AveragePrice
FROM Products;

Code Snipet 4
- Subqueries dalam klausa FROM :
  
SELECT Country, NumberOfSuppliers
FROM (
 SELECT Country, COUNT(*) AS NumberOfSuppliers
 FROM Suppliers
 GROUP BY Country
) AS CountryCounts
WHERE NumberOfSuppliers > 5;

###  Code Snipet 5
- Correlated Subqueries:

SELECT ServiceName, CategoryID, Price
FROM Services AS p1
WHERE Price = (
  SELECT MAX(Price)
  FROM Services AS p2
  WHERE p2.CategoryID = p1.CategoryID
);

## Technical Summary
Contain of information about tecnical things
-
## Spesifications
Contain of information about technology spesification
-
## Compability
Contain of compability of subject to another technology, using table for this kind of informtion.
Tidak ditemukan kompatibilitas 
## Reference
list of reference for documentation compilation, Use APA Style of citation
- W3Schools SQL Subqueries : https://www.w3schools.com/sql/sql_subqueries.asp
