---
date: 2026-12-28T09:00:00+07:00
title: "SQL Select Top"
group: "SQL"
sorts: 15
terms: "query language"
owner: Wafa Azizah
description: "Penjelasan pembatasan jumlah baris di SQL"
---

## General

`SELECT TOP` digunakan untuk membatasi jumlah baris yang ditampilkan. Ini berguna pada tabel besar berisi ribuan data, karena menampilkan terlalu banyak data dapat memengaruhi kinerja.

## Attribute

- `TOP` dipakai di SQL Server dan MS Access.
- `LIMIT` dipakai di MySQL.
- `FETCH FIRST n ROWS ONLY` dipakai di Oracle.
- `PERCENT` mengambil baris berdasarkan persentase.

## Example

Contoh memakai tabel latihan W3Schools.

###  code snipet 1

Menampilkan 5 produk.

```sql
SELECT TOP 5 * FROM Products;
```

###  code snipet 2

Menampilkan 4 pemasok.

```sql
SELECT TOP 4 * FROM Suppliers;
```

###  code snipet 3

Menampilkan 3 pelanggan dari Prancis.

```sql
SELECT TOP 3 * FROM Customers
WHERE Country = 'France';
```

###  code snipet 4

Menampilkan 3 produk termahal.

```sql
SELECT TOP 3 * FROM Products
ORDER BY Price DESC;
```

###  code snipet 5

Menampilkan 10 persen data karyawan.

```sql
SELECT TOP 10 PERCENT * FROM Employees;
```

## Security and Privacy

Input dari pengguna jangan digabungkan langsung ke dalam query karena berisiko SQL injection. Tampilkan hanya data yang diperlukan.

## Technical Summary

Tanpa `ORDER BY`, urutan baris yang diambil `TOP` tidak dijamin.

## Spesifications

Perintah pembatas baris berbeda di tiap sistem database.

## Compability

| Database | Pembatas baris |
|---|---|
| SQL Server | `TOP` |
| MS Access | `TOP` |
| MySQL | `LIMIT` |
| Oracle | `FETCH FIRST` |

## Reference

- W3Schools. (n.d.). *SQL SELECT TOP, LIMIT and FETCH FIRST*. https://www.w3schools.com/sql/sql_top.asp
