
---
date: 2026-12-29
title: SQL OR OPERATOR
group: SQL
sorts: 4
terms: OR
owner: Fiona Ardelia Syafa
description: Dokumentasi mengenai operator OR dalam SQL, meliputi pengertian, fungsi, sintaks, cara kerja, serta contoh penggunaannya untuk menggabungkan beberapa kondisi pencarian.
---

# SQL OR Operator

## General

SQL OR adalah operator logika yang digunakan untuk menggabungkan dua atau lebih kondisi dalam perintah SQL. Operator ini biasanya digunakan bersama klausa WHERE untuk mencari data berdasarkan beberapa pilihan kondisi.

Operator OR bekerja dengan menampilkan data apabila minimal salah satu kondisi bernilai benar. Artinya, tidak semua kondisi harus terpenuhi agar data dapat muncul dalam hasil pencarian.

Contohnya, ketika ingin mencari pelanggan yang berasal dari Jerman atau Spanyol, cukup salah satu kondisi negara tersebut terpenuhi agar data pelanggan ditampilkan.

### Syntax

```sql
SELECT column1, column2, ...
FROM table_name
WHERE condition1 OR condition2 OR condition3;


# Attribute
OR:	Operator logika untuk menggabungkan beberapa kondisi yang memungkinkan salah satunya bernilai benar.
WHERE:	Klausa untuk menentukan kondisi pencarian data.
SELECT:	Perintah untuk memilih kolom yang ingin ditampilkan.
FROM:	Klausa untuk menentukan tabel sumber data.
condition:	Kondisi atau syarat yang digunakan dalam pencarian data.
LIKE:	Operator untuk mencari data berdasarkan pola atau karakter tertentu.
=	: Operator perbandingan untuk memeriksa kesamaan nilai.
(): 	Tanda kurung untuk mengelompokkan kondisi agar urutan logika lebih jelas.


# Example
Contoh 1: Mencari pelanggan berdasarkan negara
SELECT *
FROM Customers
WHERE Country = 'Germany'
OR Country = 'Spain';

Contoh 2: Menggunakan lebih dari dua kondisi
SELECT *
FROM Customers
WHERE City = 'Berlin'
OR CustomerName LIKE 'G%'
OR Country = 'Norway';

Contoh 3: Menggabungkan OR dan AND
SELECT *
FROM Customers
WHERE Country = 'Spain'
AND (CustomerName LIKE 'G%' OR CustomerName LIKE 'R%');

Contoh 4: Mencari pelanggan berdasarkan kota
SELECT *
FROM Customers
WHERE City = 'Berlin'
OR City = 'London';

Contoh 5: Mencari pelanggan berdasarkan negara atau kota
SELECT *
FROM Customers
WHERE Country = 'Germany'
OR City = 'London';

# Security and Privacy
Operator OR tidak secara langsung mengatur keamanan atau privasi database. Fungsinya adalah menggabungkan beberapa kondisi dalam proses pencarian data.

Penggunaan OR perlu diperhatikan ketika diterapkan pada sistem yang memiliki pembatasan akses. Kondisi OR yang terlalu luas dapat membuat hasil pencarian mencakup lebih banyak data daripada yang diharapkan. Oleh karena itu, pengembang harus menyusun kondisi dengan tepat dan tetap menerapkan hak akses database.

# Technical Summary
SQL OR merupakan operator logika yang digunakan untuk menggabungkan beberapa kondisi pencarian.

Data akan ditampilkan apabila minimal satu kondisi bernilai benar. Operator OR dapat digunakan bersama AND dan NOT untuk membuat kondisi pencarian yang lebih kompleks.

Tanda kurung dapat digunakan untuk mengelompokkan kondisi, terutama ketika OR digabungkan dengan operator logika lainnya.

#Compatibility
Operator OR dapat digunakan pada berbagai sistem database yang mendukung SQL, seperti MySQL, MariaDB, PostgreSQL, Microsoft SQL Server, dan SQLite.

Fungsi dasar operator OR sama pada sistem database tersebut, yaitu menggabungkan beberapa kondisi dengan ketentuan minimal satu kondisi harus benar.

#Reference
W3Schools. (n.d.). SQL OR operator. https://www.w3schools.com/sql/sql_or.asp
