---
date: 2026-12-29T09:00:00+07:00
title: SQL NOT OPERATOR
group: SQL
sorts: 9
terms: query language
owner: Fiona Ardelia Syafa
description: Dokumentasi mengenai operator NOT dalam SQL, meliputi pengertian, fungsi, sintaks, cara kerja, serta contoh penggunaannya untuk membalikkan kondisi dan mengecualikan data tertentu.
---

## General
SQL NOT adalah operator logika yang digunakan untuk membalikkan suatu kondisi dalam perintah SQL. Operator ini biasanya digunakan bersama klausa WHERE untuk menampilkan data yang tidak sesuai dengan kriteria tertentu.

Operator NOT bekerja dengan membalikkan hasil suatu kondisi. Jika kondisi awal bernilai benar, NOT akan membuat hasilnya menjadi salah. Sebaliknya, jika kondisi awal bernilai salah, NOT akan membuat hasilnya menjadi benar.

Dengan menggunakan NOT, pengguna dapat mengecualikan data tertentu dari hasil pencarian.

**Syntax**

```sql
SELECT column1, column2, ...
FROM table_name
WHERE NOT condition;
```

## Attribute

- **NOT:** Operator logika yang digunakan untuk membalikkan hasil suatu kondisi.
- **WHERE:** Klausa untuk menentukan kondisi pencarian data.
- **SELECT:** Perintah untuk memilih kolom yang ingin ditampilkan.
- **FROM:** Klausa untuk menentukan tabel sumber data.
- **NOT LIKE:** Digunakan untuk mencari data yang tidak sesuai dengan pola tertentu.
- **NOT BETWEEN:** Digunakan untuk mencari nilai yang berada di luar rentang tertentu.
- **NOT IN:** Digunakan untuk mengecualikan beberapa nilai dari hasil pencarian.
- **IS NOT NULL:** Digunakan untuk mencari data yang memiliki nilai atau bukan NULL.
- **NOT EXISTS:** Digunakan untuk memeriksa bahwa suatu subquery tidak menghasilkan data.

## Example

### Code Snipet 1
**Menggunakan operator NOT**

```sql
SELECT *
FROM Products
WHERE NOT Category = 'Beverages';
```

### Code Snipet 2 
**Menggunakan NOT LIKE**

```sql
SELECT *
FROM Products
WHERE ProductName NOT LIKE 'A%';
```

### Code Snipet 3
**Menggunakan NOT BETWEEN**

```sql
SELECT *
FROM Products
WHERE Price NOT BETWEEN 50 AND 100;
```

### Code Snipet 4 
**Menggunakan NOT IN**

```sql
SELECT *
FROM Products
WHERE CategoryID NOT IN (1, 3, 5);
```

### Code Snipet 5 
**Menggunakan NOT dengan operator lebih besar**

```sql
SELECT *
FROM Products
WHERE NOT Price > 500;
```

## Security and Privacy

Operator NOT tidak secara langsung mengatur keamanan atau privasi database. Operator ini hanya digunakan untuk membalikkan kondisi pencarian dan mengecualikan data tertentu.

Pengembang perlu memastikan bahwa penggunaan NOT tidak dianggap sebagai pengganti sistem keamanan database. Pembatasan akses tetap harus dilakukan melalui pengaturan hak akses pengguna dan mekanisme keamanan lainnya.

## Technical Summary

SQL NOT merupakan operator logika yang digunakan untuk membalikkan hasil suatu kondisi dalam perintah SQL.

## Spesifications
tidak ditemukan

## Compatibility

Operator NOT dapat digunakan pada berbagai sistem database yang mendukung SQL, seperti MySQL, MariaDB, PostgreSQL, Microsoft SQL Server, dan SQLite.

Bentuk penggunaan dasar operator NOT memiliki fungsi yang sama pada sistem database tersebut. Namun, dukungan terhadap beberapa fungsi atau sintaks tambahan dapat berbeda sesuai dengan sistem database yang digunakan.

## Reference

W3Schools. (n.d.). SQL NOT operator. https://www.w3schools.com/sql/sql_not.asp

Operator NOT dapat digunakan bersama klausa WHERE dan beberapa operator lain, seperti LIKE, BETWEEN, dan IN.
