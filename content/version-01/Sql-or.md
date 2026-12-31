---
date: 2026-12-29T09:00:00+07:00
title: SQL OR OPERATOR
group: SQL
sorts: 8
terms: query language
owner: Fiona Ardelia Syafa
description: Dokumentasi mengenai operator OR dalam SQL, meliputi pengertian, fungsi, sintaks, cara kerja, serta contoh penggunaannya untuk menggabungkan beberapa kondisi pencarian yang salah satunya harus terpenuhi.
---

## General

SQL OR adalah operator yang digunakan untuk menggabungkan dua atau lebih kondisi dalam perintah SQL. Operator ini biasanya digunakan bersama WHERE untuk mencari data berdasarkan beberapa pilihan kondisi.

Operator OR berfungsi untuk mencari data berdasarkan beberapa pilihan atau kemungkinan. Kalau pake operator ini, kita bisa mendapatkan data yang sesuai dengan salah satu kondisi yang ditentuin.

Data akan ditampilkan jika salah satu kondisi bernilai benar. Jadi, ga semua kondisi harus terpenuhi biar data bisa muncul. Misal, kita mau cari pelanggan yang berasal dari Jerman atau Spanyol.

Ada 2 kondisi yang digunakan:
- Pelanggan berasal dari Jerman.
- Pelanggan berasal dari Spanyol.

Jika salah satu kondisinya udah sesuai, data pelanggan bakal tetap ditampilkan.

**Syntax**

```sql
SELECT column1, column2, ...
FROM table_name
WHERE condition1 OR condition2 OR condition3;
```

## Attribute

- **OR:** Operator untuk menggabungkan dua atau lebih kondisi, dengan salah satu kondisi harus bernilai benar agar data ditampilkan.
- **WHERE:** Klausa yang digunakan untuk menentukan kondisi dalam pencarian data.
- **SELECT:** Perintah untuk memilih kolom yang ingin ditampilkan.
- **FROM:** Klausa untuk menentukan tabel yang menjadi sumber data.
- **condition:** Syarat atau ketentuan yang digunakan untuk menyaring data.
- **LIKE:** Operator untuk mencari data berdasarkan pola atau karakter tertentu.
- **=:** Operator perbandingan untuk memeriksa kesamaan nilai.
- **AND:** Operator untuk menggabungkan kondisi yang semuanya harus bernilai benar.

## Example

### Code Snipet 1
**Mencari pelanggan berdasarkan negara**

```sql
SELECT *
FROM Customers
WHERE Country = 'Germany'
OR Country = 'Spain';
```

### Contoh Snipet 2 
**Menggunakan lebih dari dua kondisi**

```sql
SELECT *
FROM Customers
WHERE City = 'Berlin'
OR CustomerName LIKE 'G%'
OR Country = 'Norway';
```

### Code Snipet 3
**Menggabungkan OR dan AND**

```sql
SELECT *
FROM Customers
WHERE Country = 'Spain'
AND (CustomerName LIKE 'G%' OR CustomerName LIKE 'R%');
```

### Code Snipet 4 
**Mencari pelanggan berdasarkan kota**

```sql
SELECT *
FROM Customers
WHERE City = 'Berlin'
OR City = 'London';
```

### Code Snipet 5
**Mencari pelanggan berdasarkan negara dan kota**

```sql
SELECT *
FROM Customers
WHERE Country = 'Germany'
OR City = 'London';
```

## Security and Privacy

Operator OR tidak secara langsung mengatur keamanan atau privasi data. Operator ini hanya digunakan untuk menggabungkan beberapa kondisi pencarian agar data yang sesuai dengan salah satu kondisi dapat ditampilkan.

Pengembang tetap harus menerapkan pengaturan hak akses database agar pengguna hanya dapat melihat data yang memang diizinkan.

## Technical Summary

SQL OR merupakan operator logika yang digunakan untuk menggabungkan dua atau lebih kondisi dalam klausa WHERE.

Hasil pencarian akan menampilkan data apabila minimal salah satu kondisi bernilai benar. Jika seluruh kondisi bernilai salah, data tidak akan ditampilkan.

## Spesifications
tidak ditemukan

## Compatibility

| No. | Operator OR dapat digunakan pada berbagai sistem manajemen database yang mendukung SQL |
|---|---|
| 1. | MySQL |
| 2. | MariaDB |
| 3. | PostgreSQL |
| 4. | Microsoft SQL Server |
| 5. | SQLite |
| 6. | Penulisan dasar operator OR memiliki fungsi yang sama pada sistem database tersebut, meskipun beberapa sintaks tambahan dapat berbeda. |
## Reference

W3Schools. (n.d.). SQL OR operator. https://www.w3schools.com/sql/sql_or.asp
