---
date: 2026-12-28T09:00:00+07:00
title: "SQL Aggregate Functions"
group: "SQL"
sorts: 16
terms: "query language"
owner: Wafa Azizah
description: "Penjelasan fungsi agregat di SQL"
---

## General

Aggregate function melakukan perhitungan pada sekumpulan nilai dan menghasilkan satu nilai. Fungsi ini sering dipakai bersama `GROUP BY` untuk menghitung tiap kelompok.

## Attribute

- `MIN()` mencari nilai terkecil.
- `MAX()` mencari nilai terbesar.
- `COUNT()` menghitung jumlah baris.
- `SUM()` menjumlahkan nilai.
- `AVG()` menghitung rata-rata.

## Example

Contoh memakai tabel latihan W3Schools.

###  code snipet 1

Menghitung jumlah pemasok.

```sql
SELECT COUNT(*) FROM Suppliers;
```

###  code snipet 2

Menjumlahkan seluruh barang yang dipesan.

```sql
SELECT SUM(Quantity) FROM OrderDetails;
```

###  code snipet 3

Menghitung rata-rata harga produk.

```sql
SELECT AVG(Price) FROM Products;
```

###  code snipet 4

Mencari harga produk termurah.

```sql
SELECT MIN(Price) FROM Products;
```

###  code snipet 5

Mencari harga produk termahal.

```sql
SELECT MAX(Price) FROM Products;
```

## Security and Privacy

Input dari pengguna jangan digabungkan langsung ke dalam query karena berisiko SQL injection. Tampilkan hanya data yang diperlukan.

## Technical Summary

Aggregate function mengabaikan nilai `NULL`, kecuali `COUNT(*)`.

## Spesifications

Kelima fungsi di atas tersedia di sistem database SQL yang umum.

## Compability

| Database | Aggregate function |
|---|---|
| SQL Server | Didukung |
| MS Access | Didukung |
| MySQL | Didukung |
| Oracle | Didukung |

## Reference

- W3Schools. (n.d.). *SQL aggregate functions*. https://www.w3schools.com/sql/sql_aggregate_functions.asp
