---
date: 2026-12-27
title: SQL NOT OPERATOR
group: SQL
sorts: 1
terms: NOT
owner: Fiona Ardelia Syafa
description: Dokumentasi mengenai penggunaan operator NOT dalam SQL
---

## General
 SQL NOT adalah operator yang digunakan untuk membalikkan suatu kondisi dalam perintah SQL

### 1. Sintaks SQL AND

SELECT column1, column2, ...
FROM table_name
WHERE NOT condition;    

### 2. Fungsi
OPERATOR NOT berfungsi untuk mengecualikan data tertentu dari hasil pencarian. Dengan menggunakan NOT, kita bisa nyari data yang ga termasuk kriteria yang udah ditentuin

### 3. Cara kerja
Cara kerja NOT itu membalikkan hasil kondisi. Jika suatu kondisi benar, maka NOT bakal salah, begitu juga sebaliknya. Jadi, data yang memenuhi kondisi yang dikecualikan tidak akan ditampilin
Misal, kita mau cari produk yang bukan berasal dari kategori makanan Kondisi yang digunakan adalah: kategori produk tidak sama dengan makanan
Dengan menggunakan NOT, produk yang termasuk kategori makanan ga akan ditampilin

## Attribute
Beberapa hal yang perlu diperhatikan dalam penggunaan operator NOT:

1. operator NOT buat balikin hasil suatu kondisi
2. operator NOT digunain barenngan sama operator perbandingan
3. operator NOT bisa di kombinasiin sama LIKE, BETWEEN, dan IN
4. operator NOT bisa buat pengecualian data berdasarkan kriteria tertentu

## Example

###  Contoh 1
Menggunakan operator NOT

SELECT *
FROM Products
WHERE NOT Category = 'Beverages';

###  Contoh 2
Menggunakan NOT LIKE 

SELECT *
FROM Products
WHERE ProductName NOT LIKE 'A%';

###  Contoh 3
Menggunakan NOT BETWEEN

SELECT *
FROM Products
WHERE Price NOT BETWEEN 50 AND 100;

###  Contoh 4
Menggunakan NOT IN 

SELECT *
FROM Products
WHERE CategoryID NOT IN (1, 3, 5);

###  Contoh 5
Menggunakan NOT dengan operator lebih besar

SELECT *
FROM Products
WHERE NOT Price > 500;

## Security and Privacy
operator NOT buat mengecualikan data berdasarkan kondisi tertentu. Operator NOT juga bisa membantu membatasi hasil pencarian biar data yang sesuai sama kebutuhan ditampilin

# Technical Summary
operator NOT adalah operator SQL yang digunakan untuk gabungin beberapa kondisi biasanya digunain bersama 'WHERE' buat cari data
Operator ini bisa dikombinasiin sama operator lain, seperti NOT LIKE, NOT BETWEEN, dan NOT IN

## Spesifications
tidak ada spesifikasi khusus

## Compability
operator NOT bagian dari sintaks SQL yang digunakan pada sistem database

## Reference
1. W3Schools. (n.d.). SQL NOT Operator. https://www.w3schools.com/sql/sql_not.asp
