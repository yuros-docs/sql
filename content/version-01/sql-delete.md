---
date: 2026-12-27T23:18:00+07:00
title: SQL Delete 
group: SQL
sorts: 14
terms: "database"
owner: Raihan Ahmad Priyono
description: menjelaskan bagaimana pernyataan SQL Delete bisa menghapus data dalam tabel basis data
---

## General
Pernyataan Delete digunakan untuk menghapus catatan yang sudah ada dalam sebuah tabel

## Attribute
Delete From: Perintah utama SQL uuntuk memulai program penghapusan baris data

table_name: identifikasi tabel yang ingin dihapus

Where: menentukan kondisi penyaringan baris mana saja yang akan dihapus

## Example
merupakan contoh menggunakan tabel customer pada halaman web w3school
 
###  code snipet 1
```
DELETE FROM Customers
WHERE CustomerName = 'Alfreds Futterkiste';
```

###  code snipet 2
```
DELETE FROM Customers;
```

###  code snipet 3
```
DELETE FROM Customers
WHERE CustomerID = 1;
```

###  code snipet 4
```
DELETE FROM Customers
WHERE Country = 'Mexico';
```

###  code snipet 5
```
DELETE FROM Customers
WHERE Country = 'Germany' AND City = 'Berlin';
```

## Security and Privacy
Pernyataan delete ini memiliki dampak langsung pada kemanan dan integritas data yang dimana dapat menyebabkan resiko kehilangan data massal, kerentanan SQLinnjection, dan juga mitigasi

## Technical Summary
DELETE termasuk dalam kategori perintah DML (Data Manipulation Language) pada SQL

Berbeda dengan TRUNCATE TABLE atau DROP TABLE, perintah DELETE menghapus baris satu per satu dan mencatat setiap penghapusan pada transaction log sehingga dapat dibatalkan (rollback) jika berada dalam sebuah transaksi

Indeks pada kolom yang digunakan dalam klausa WHERE sangat membantu mempercepat proses pencarian baris yang akan dihapus pada tabel berukuran besar

## Spesifications
Standar Bahasa: ANSI SQL

Kategori Perintah: DML

## Compability
| Teknologi | Status Kompabilitas | Keterangan |
| --- | --- | --- |
| MySQL | didukung penuh| Mendukung UPDATE, termasuk UPDATE dengan JOIN dan LIMIT |
| PostgreSQL | didukung penuh | Mendukung standar ANSI UPDATE serta klausa tambahan seperti RETURNING dan FROM |
| Microsoft SQL Server | didukung penuh | Mendukung standar UPDATE, TOP, dan FROM dengan JOIN |
| Oracle Database |didukung penuh| Mendukung standar ANSI UPDATE dan pembaruan melalui subquery |
| SQLite |didukung penuh| Mendukung standar UPDATE untuk aplikasi ringan dan embedded |

## Reference
W3Schools. (t.t.). SQL DELETE statement. Diakses pada 27 Desember 2026, dari https://www.w3schools.com/sql/sql_delete.asp
