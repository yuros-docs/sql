---
date: 2026-12-27
title: SQL OR OPERATOR
group: SQL
sorts: 1
terms: OR
owner: Fiona Ardelia Syafa
description: Dokumentasi mengenai penggunaan operator OR dalam SQL
---

## General
SQL OR adalah operator yang digunakan untuk menggabungkan dua atau lebih kondisi dalam perintah SQL

### 1. Sintaks SQL OR

SELECT column1, column2, ...
FROM table_name
WHERE condition1 OR condition2 OR condition3;

### 2. Fungsi
operator OR berfungsi untuk mencari data berdasarkan beberapa pilihan atau kemungkinan. Kalo pake operator ini, kita bisa mendapatkan data yang sesuai dengan salah satu kondisi yang ditentuin

### 3. Cara kerja
Data akan ditampilkan jika salah satu kondisi bernilai benar. Jadi, ga semua kondisi harus terpenuhi biar data bisa muncul. Misal, kita mau cari pelanggan yang berasal dari Jerman atau Spanyol
Ada 2 kondisi yang digunakan:
- Pelanggan berasal dari Jerman
- Pelanggan berasal dari Spanyol
Jika salah satu kondisi nya udah sesuai, data pelanggan bakal tetap ditampilkan

## Attribute
Ada beberapa hal yang bisa diperhatikan dalam penggunaan operator AND:

1. operator OR bisa digunakan untuk gabungin dua atau lebih kondisi
2. semua kondisi yang digabungin harus true nilai nya
3. operator AND bisa digunakan bersama operator lain, kaya `=`, `>`, `<`, dan `LIKE`
4. operator OR bisa juga digabung sama AND
## Example

###  Contoh 1
Mencari pelanggan berdasarkan negara

SELECT *
FROM Customers
WHERE Country = 'Germany'
OR Country = 'Spain'

###  Contoh 2
Menggunakan lebih dari dua kondisi

SELECT *
FROM Customers
WHERE City = 'Berlin'
OR CustomerName LIKE 'G%'
OR Country = 'Norway';

###  Contoh 3
Menggabungkan OR dan AND

SELECT *
FROM Customers 
WHERE Country = 'Spain'
AND (CustomerName LIKE 'G%' OR CustomerName LIKE 'R%');

###  Contoh 4
Mencari pelanggan berdasarkan kota 

SELECT *
FROM Customers
WHERE City = 'Berlin'
OR City = 'London';

###  Contoh 5
Mencari pelanggan berdasarkan negara dan kota

SELECT *
FROM Customers
WHERE Country = 'Germany'
OR City = 'London';

## Security and Privacy
operator OR digunakan buat nyaring data berdasarkan beberapa kondisi. Penggunaan operator OR harus diliat jelas, karena kondisi yang terlalu luas pencariannya bakal banyak data yang ditampilin nantinya

# Technical Summary
operator OR adalah operator SQL yang digunakan untuk gabungin beberapa kondisi biasanya digunain bersama 'WHERE' buat cari data

## Spesifications
tidak ada spesifikasi khusus

## Compability
operator OR bagian dari sintaks SQL yang digunakan pada sistem database

## Reference
1. W3Schools. (n.d.). *SQL OR Operator*. https://www.w3schools.com/sql/sql_or.asp
