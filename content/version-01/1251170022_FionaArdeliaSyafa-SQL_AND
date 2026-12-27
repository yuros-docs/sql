---
date: 2026-12-27
title: SQL AND OPERATOR
group: SQL
sorts: 1
terms: AND
owner: Fiona Ardelia Syafa
description: Dokumentasi mengenai penggunaan operator AND dalam SQL
---

## General
SQL AND adalah operator yang digunakan untuk menggabungkan dua atau lebih kondisi dalam perintah SQL

### 2. Sintaks SQL AND

SELECT column1, column2, ...
FROM table_name
WHERE condition1 AND condition2 AND condition3 ...;

Keterangan:
- 'SELECT' : digunakan untuk menentukan kolom yang ingin ditampilkan
- 'FROM' : digunakan untuk menentukan tabel yang akan dicari
- 'WHERE' : digunakan untuk memberikan kondisi pencarian
- 'AND' : digunakan untuk menggabungkan beberapa kondisi yang semuanya harus terpenuhi

## Attribute
Ada beberapa hal yang bisa diperhatikan dalam penggunaan operator AND:

1. operator AND bisa digunakan untuk gabungin dua atau lebih kondisi
2. semua kondisi yang digabungin harus true nilai nya
3. operator AND bisa digunakan bersama operator lain, kaya `=`, `>`, `<`, dan `LIKE`
4. operator AND bisa juga digabung sama OR
## Example

###  Contoh 1
Mencari pelanggan berdasarkan negara dan nama

SELECT *
FROM Customers
WHERE Country = 'Spain'
AND CustomerName LIKE 'G%;

###  Contoh 2
Menggunakan lebih dari dua kondisi

SELECT *
FROM Customers
WHERE Country = 'Brazil'
AND City = 'Rio de Janeiro'
AND CustomerID > 50;

###  Contoh 3
Menggabungkan AND dan OR

SELECT *
FROM Customers
WHERE Country = 'Spain'
AND (Customers LIKE 'G%' OR CustomerName LIKE 'R%');

###  Contoh 4
Mencari pelanggan berdasarkan kota dan negara

SELECT *
FROM Customers
WHERE Country = 'Germany'
AND City = 'Berlin'

###  Contoh 5
Mencari pelanggan berdasarkan negara dan kode pos

SELECT *
FROM Customers
WHERE Country = 'Germany'
AND PostalCode = '12209'

## Security and Privacy
operator AND buat nyaring data berdasarkan beberapa kondisi. Tapi, operator ini ga secara langsung ngasih perlindungan keamanan atau ngatur hak akses pengguna pada database

## Technical Summary
operator AND adalah operator SQL yang digunakan untuk gabungin beberapa kondisi biasanya digunain bersama 'WHERE' buat cari data

## Spesifications
tidak ada spesifikasi khusus

## Compability
operator AND itu bagian dari sintaks SQL yang umum digunakan pada berbagai sistem database

## Reference
1. W3Schools. (n.d.). SQL AND Operator. https://www.w3schools.com/sql/sql_and.asp
