---
date: 2026-12-27T22:00:00+07:00
title: SQL Update 
group: SQL
sorts: 13
terms: "programing"
owner: Raihan Ahmad Priyono
description: menjelaskan bagaimana pernyataan SQL Update bisa memodifikasi data dalam tabel basis data
---

## General
Pernyataan update digunakan untuk memperbarui atau memodifikasi satu atau lebih catatan dalam sebuah tabel

## Attribute
Update: perintah utama SQL untuk memulai program pembaruan data

table_name: identifikasi tabel yang ingin diperbarui

Set: menentukan kolom mana yang nilainya akah diubah beserta nilai barunya

Where: menentukan kondisi penyaringan baris mana saja yang akan diperbarui

## Example
merupakan contoh menggunakan tabel customer pada halaman web w3school
 
###  code snipet 1
UPDATE Customers
SET ContactName = 'Alfred Schmidt', City = 'Frankfurt'
WHERE CustomerID = 1;

###  code snipet 2
UPDATE Customers
SET ContactName = 'Juan'
WHERE Country = 'Mexico';

###  code snipet 3
UPDATE Customers
SET ContactName = 'Juan';

###  code snipet 4
UPDATE Customers
SET City = 'Berlin'
WHERE CustomerName = 'Alfreds Futterkiste';

###  code snipet 5
UPDATE Customers
SET City = 'Moskow'
WHERE CustomerName = 'Berglunds snabbköp';

## Security and Privacy

Pernyataan update  ini memiliki dampak langsung pada kemanan dan integeritas data yang dimana dapat menyebabkan resiko kehilangan, kerentanan SQL injection, dan mitigasi. Sehingga dalam penggunaan pernyataan SQL Update harus berhati-hati dan oleh orang yang berwenang terhadap data tersebut.

## Technical Summary
UPDATE termasuk dalam kategori perintah DML (Data Manipulation Language) pada SQL

Indeks pada kolom yang digunakan dalam klausa WHERE sangat memengaruhi performa eksekusi UPDATE pada tabel berukuran besar.

## Spesifications
Standar Bahasa: ANSI SQL

Kategori Perintah: DML

## Compability
Pernyataan ini memiliki kompabilitas dengan MySQL, PostgreSQL, Microsoft  SQL Sever, dan SQLite.

## Reference
https://www.w3schools.com/sql/sql_update.asp
