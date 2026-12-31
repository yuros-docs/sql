---
date: 2026-12-29t09:00:00+07:00
title: SQL AND OPERATOR
group: SQL
sorts: 7
terms: query language
owner: Fiona Ardelia Syafa
description: Dokumentasi mengenai operator AND dalam SQL, meliputi pengertian, fungsi, sintaks, cara kerja, serta contoh penggunaannya untuk menggabungkan beberapa kondisi pencarian yang harus terpenuhi secara bersamaan.
---

## General
SQL AND adalah operator yang digunakan untuk menggabungkan dua atau lebih kondisi dalam perintah SQL. Operator ini biasanya digunakan bersama perintah WHERE untuk mencari data berdasarkan beberapa syarat sekaligus.

Cara kerja AND adalah semua kondisi yang ditentukan harus bernilai benar agar data dapat ditampilkan. Jika terdapat salah satu kondisi yang tidak sesuai, data tersebut tidak akan muncul dalam hasil pencarian.

Operator AND cocok digunakan ketika ingin mencari data yang memiliki lebih dari satu kriteria.

**Syntax**

```sql
SELECT column1, column2, ...
FROM table_name
WHERE condition1 AND condition2 AND condition3;
```

## Attribute

- **AND:** Operator untuk menggabungkan dua atau lebih kondisi yang semuanya harus bernilai benar.
- **WHERE:** Klausa yang digunakan untuk menentukan kondisi dalam pencarian data.
- **SELECT:** Perintah untuk memilih kolom yang ingin ditampilkan.
- **FROM:** Klausa untuk menentukan tabel yang menjadi sumber data.
- **condition:** Syarat atau ketentuan yang digunakan untuk menyaring data.
- **LIKE:** Operator untuk mencari data berdasarkan pola atau karakter tertentu.
- **=:** Operator perbandingan untuk memeriksa kesamaan nilai.
- **>:** Operator perbandingan untuk memeriksa apakah suatu nilai lebih besar dari nilai lainnya.

## Example

### Code Snipet 1
**Mencari pelanggan berdasarkan negara dan nama**

```sql
SELECT *
FROM Customers
WHERE Country = 'Spain'
AND CustomerName LIKE 'G%';
```

### Code Snipet 2 
**Menggunakan lebih dari dua kondisi**

```sql
SELECT *
FROM Customers
WHERE Country = 'Brazil'
AND City = 'Rio de Janeiro'
AND CustomerID > 50;
```

### Code Snipet 3
**Menggabungkan AND dan OR**

```sql
SELECT *
FROM Customers
WHERE Country = 'Spain'
AND (CustomerName LIKE 'G%' OR CustomerName LIKE 'R%');
```

### Code Snipet 4
**Mencari pelanggan berdasarkan kota dan negara**

```sql
SELECT *
FROM Customers
WHERE Country = 'Germany'
AND City = 'Berlin';
```

### Code Snipet 5
**Mencari pelanggan berdasarkan negara dan kode pos**

```sql
SELECT *
FROM Customers
WHERE Country = 'Germany'
AND PostalCode = '12209';
```

## Security and Privacy

Operator AND tidak secara langsung mengatur keamanan atau privasi data. Operator ini hanya membantu menyaring data berdasarkan beberapa kondisi.

Namun, operator AND dapat digunakan untuk membatasi hasil pencarian agar data yang ditampilkan lebih sesuai dengan kebutuhan. Pengembang tetap harus menerapkan pengaturan hak akses database agar pengguna hanya dapat melihat data yang memang diizinkan.

## Technical Summary

SQL AND merupakan operator logika yang digunakan untuk menggabungkan beberapa kondisi dalam klausa WHERE.

Hasil pencarian hanya menampilkan data apabila seluruh kondisi bernilai benar. Jika salah satu kondisi bernilai salah, data tidak akan ditampilkan.

## Spesifications
tidak ditemukan

## Compatibility

| No. | Operator AND dapat digunakan pada berbagai sistem manajemen database yang mendukung SQL |
|---|---|
| 1. | MySQL |
| 2. | MariaDB |
| 3. | PostgreSQL |
| 4. | Microsoft SQL Server |
| 5. | SQLite |
| 6. | Penulisan dasar operator AND memiliki fungsi yang sama pada sistem database tersebut, meskipun beberapa sintaks tambahan dapat berbeda. |
## Reference

W3Schools. (n.d.). SQL AND operator. https://www.w3schools.com/sql/sql_and.asp
